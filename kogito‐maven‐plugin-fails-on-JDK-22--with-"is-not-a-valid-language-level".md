# kogito-maven-plugin fails on JDK 22+ with "is not a valid language level"

## Problem

After migrating from Drools/Kogito 10.1.0 to 10.2.0, `kogito-maven-plugin:generateModel` fails on JDK 22+ with:

```
value '24' is not a valid language level
```

## Root Cause

Two changes between 10.1.0 and 10.2.0 combine to cause this:

### 1. kogito-runtimes: parameter changed (PR #4058)

In **10.1.0**, the mojo read `maven.compiler.source` and `maven.compiler.target` (two separate parameters):

```java
@Parameter(defaultValue = "17", property = "maven.compiler.source")
private String compilerSourceJavaVersion;
@Parameter(defaultValue = "17", property = "maven.compiler.target")
private String compilerTargetJavaVersion;
```

In **10.2.0**, it reads `maven.compiler.release` (single parameter):

```java
@Parameter(defaultValue = "17", property = "maven.compiler.release")
protected String mavenCompilerJavaVersion;
```

So in 10.1.0, if a user only set `<maven.compiler.release>24</maven.compiler.release>` (which is common), the plugin didn't read that property and defaulted to "17" — a silent downgrade by parameter mismatch. If they set `<maven.compiler.source>24</maven.compiler.source>`, the value passed through.

### 2. drools: validation added to setters (PR #6569)

In drools **10.1.0**, `JavaCompilerSettings.setSourceVersion()` / `setTargetVersion()` were plain setters with **no validation** — any value was accepted and passed straight to the native `javac` compiler.

In drools **10.2.0**, these setters now validate against `LANGUAGE_LEVELS`:

```java
protected static final String[] LANGUAGE_LEVELS = new String[]{..."17", "18", "19", "20", "21"...};
```

Any value not in this list throws `RuntimeException("value '24' is not a valid language level")`.

### Combined effect

10.2.0 now correctly reads `maven.compiler.release` (fixing the parameter mismatch), but the new validation immediately rejects any value > 21.

Note: `drools.dialect.java.compiler.lnglevel` is **not used** by `kogito-maven-plugin`.

## What "worked fine on 10.1.0" actually meant

The claim "Java 24 worked fine with 10.1.0" is almost certainly the silent downgrade scenario.

### Verified with `kogito-java25-demo-10.1.0/` (JDK 25 + kogito 10.1.0)

| POM properties set | Plugin reads source/target as | Generated class major version | Actual behavior |
|---|---|---|---|
| `maven.compiler.release=25` only | "17" / "17" (defaults) | 61 (Java 17) | **Silent downgrade** — plugin doesn't read `maven.compiler.release` |
| `maven.compiler.source=25` only | "25" / "17" | N/A | **javac error**: `specified target release 17 is too old for the specified source release 25` |
| `maven.compiler.source=25` + `maven.compiler.target=25` | "25" / "25" | 69 (Java 25) | **Actually compiled at level 25** — no validation in drools 10.1.0 |

Most users set only `maven.compiler.release`, which means 10.1.0 was silently compiling generated code at Java 17, not at their intended level.

## Workaround

Override `mavenCompilerJavaVersion` in the plugin configuration. This only affects DRL compilation — application code still compiles at the JDK's release level:

```xml
<plugin>
  <groupId>org.kie.kogito</groupId>
  <artifactId>kogito-maven-plugin</artifactId>
  <version>${kogito.version}</version>
  <executions>
    <execution>
      <goals>
        <goal>generateModel</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <mavenCompilerJavaVersion>21</mavenCompilerJavaVersion>
  </configuration>
</plugin>
```

## Verified

### `kogito-java25-demo-10.2.0/` (JDK 25 + kogito 10.2.0)

- **Without workaround**: `mvn process-classes` fails with `value '25' is not a valid language level`
- **With workaround**: builds and tests pass — DRL compiles at level 21, application code compiles at level 25
- **Java 25 feature used**: `LoanService.java` uses `java.util.stream.Gatherers.windowFixed()` (JEP 485, finalized in Java 24), which does not exist at `--release 21`, proving the workaround does not restrict application code
- **Rule unit test**: `LoanUnitTest.java` fires rules and executes the `FindApproved` query, confirming the generated executable model works correctly on JDK 25

### `kogito-java25-demo-10.1.0/` (JDK 25 + kogito 10.1.0)

- Requires Spring Boot upgrade to 3.5.x (10.1.0 bundles 3.4.3 whose ASM doesn't support Java 25 class format)
- With `maven.compiler.release=25` only: generated classes compile at level 17 (silent downgrade, confirmed via `javap -verbose`)
- With `maven.compiler.source=25` + `maven.compiler.target=25`: generated classes compile at level 25 (confirmed major version 69)

## Suggested Zulip Reply

> Drools supports up to language level 21 for DRL compilation. In 10.1.0, the kogito-maven-plugin read `maven.compiler.source`/`maven.compiler.target` (not `maven.compiler.release`), and the drools setters had no validation. If you only set `maven.compiler.release=24` (which is common), the plugin didn't see it and defaulted both source/target to "17" — the generated executable model code was silently compiled at Java 17 level, not 24. In 10.2.0, the plugin now correctly reads `maven.compiler.release`, but drools added validation that rejects levels > 21. You can set `<mavenCompilerJavaVersion>21</mavenCompilerJavaVersion>` in the kogito-maven-plugin configuration to fix the error without restricting your application code:
>
> ```xml
> <plugin>
>   <groupId>org.kie.kogito</groupId>
>   <artifactId>kogito-maven-plugin</artifactId>
>   <configuration>
>     <mavenCompilerJavaVersion>21</mavenCompilerJavaVersion>
>   </configuration>
> </plugin>
> ```