# Compiling drools exec-model generated codes

In https://github.com/apache/incubator-kie-drools/issues/6576#issuecomment-4455852370 , I have found that Eclipse Compiler (ECJ) is 5x faster than Native Compiler (JDK built-in) when compiling drools exec-model generated codes.

```
ECLIPSE (java -jar target/drools-benchmarks.jar -jvmArgs "-Xms4g -Xmx4g -Ddrools.dialect.java.compiler=ECLIPSE" org.drools.benchmarks.buildtime.BuildKJarFromResourceBenchmark.createKJarFromResource -p useCanonicalModel=true -f 1)

Benchmark                                              (numberOfRules)  (useCanonicalModel)  Mode  Cnt    Score   Error  Units
BuildKJarFromResourceBenchmark.createKJarFromResource              100                 true  avgt    5   43.731 ± 4.074  ms/op
BuildKJarFromResourceBenchmark.createKJarFromResource              500                 true  avgt    5  161.445 ± 3.511  ms/op
BuildKJarFromResourceBenchmark.createKJarFromResource             1000                 true  avgt    5  311.863 ± 6.532  ms/op

NATIVE (java -jar target/drools-benchmarks.jar -jvmArgs "-Xms4g -Xmx4g -Ddrools.dialect.java.compiler=NATIVE" org.drools.benchmarks.buildtime.BuildKJarFromResourceBenchmark.createKJarFromResource -p useCanonicalModel=true -f 1)

Benchmark                                              (numberOfRules)  (useCanonicalModel)  Mode  Cnt     Score    Error  Units
BuildKJarFromResourceBenchmark.createKJarFromResource              100                 true  avgt    5   256.954 ±  5.410  ms/op
BuildKJarFromResourceBenchmark.createKJarFromResource              500                 true  avgt    5   961.315 ± 27.068  ms/op
BuildKJarFromResourceBenchmark.createKJarFromResource             1000                 true  avgt    5  1827.032 ± 33.900  ms/op
```

# Simple POJO benchmark

Then I did simple POJO compilation benchmark.

https://github.com/tkobayas/kie-benchmarks/blob/ECJ-vs-Native/drools-benchmarks-parent/drools-benchmarks-quick/src/main/java/org/drools/benchmarks/quick/CompilePojoClassesBenchmark.java

Result:
```
Benchmark                            (compilerType)  (numberOfClasses)  Mode  Cnt    Score   Error  Units
CompilePojoClassesBenchmark.compile          NATIVE                 10  avgt   15   30.990 ± 0.957  ms/op
CompilePojoClassesBenchmark.compile          NATIVE                100  avgt   15   40.620 ± 0.594  ms/op
CompilePojoClassesBenchmark.compile          NATIVE               1000  avgt   15  166.389 ± 4.246  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                 10  avgt   15    0.857 ± 0.012  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                100  avgt   15    3.320 ± 0.081  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE               1000  avgt   15   31.574 ± 0.298  ms/op
```
ECJ is still much faster.

# Possible improvement in NativeJavaCompiler (Not a real solution)

Firstly, I wonder if NativeJavaCompiler uses the native compiler API inefficiently. Claude suggested that
1) Cache StandardJavaFileManager (https://github.com/apache/incubator-kie-drools/commit/1d3e41ca78594b178794870203b5476cb613d3d9)
2) Cache classesInExternalJars (https://github.com/apache/incubator-kie-drools/commit/4c4345825f669897871cebdf277b9fee38d04794)

```
Benchmark                            (compilerType)  (numberOfClasses)  Mode  Cnt    Score   Error  Units
CompilePojoClassesBenchmark.compile          NATIVE                 10  avgt   15   23.356 ± 0.478  ms/op
CompilePojoClassesBenchmark.compile          NATIVE                100  avgt   15   34.351 ± 1.461  ms/op
CompilePojoClassesBenchmark.compile          NATIVE               1000  avgt   15  164.662 ± 3.313  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                 10  avgt   15    0.873 ± 0.008  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                100  avgt   15    3.344 ± 0.033  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE               1000  avgt   15   31.354 ± 0.240  ms/op
```

It reduced some initial overhead, but not much in the long run. Also the caching is not a safe solution in case of reusing the compiler in different settings.

# async-profiler

Download the report HTML, and then open it with your local browser.
* [NATIVE report](https://github.com/tkobayas/kie-benchmarks/blob/ECJ-vs-Native/drools-benchmarks-parent/drools-benchmarks-quick/profile-cpu/org.drools.benchmarks.quick.CompilePojoClassesBenchmark.compile-AverageTime-compilerType-NATIVE-numberOfClasses-1000/flame-cpu-forward.html)
* [ECLIPSE report](https://github.com/tkobayas/kie-benchmarks/blob/ECJ-vs-Native/drools-benchmarks-parent/drools-benchmarks-quick/profile-cpu/org.drools.benchmarks.quick.CompilePojoClassesBenchmark.compile-AverageTime-compilerType-ECLIPSE-numberOfClasses-1000/flame-cpu-forward.html) 

## CPU Flame Graph Analysis (1000 classes, original code) by Claude

Profiled with async-profiler to understand where each compiler spends CPU time.

### Native (javac) — 1017 samples

| Phase | Samples | % | ~ms |
|-------|---------|---|-----|
| `parseFiles` | 86 | 8.5% | ~14 |
| `initModules` | 10 | 1.0% | ~2 |
| `enterTrees` (type resolution) | 251 | 24.7% | **~41** |
| `enterDone` (annotations) | 47 | 4.6% | ~8 |
| `attribute` (type checking) | 188 | 18.5% | ~31 |
| `flow` (flow analysis) | 30 | 3.0% | ~5 |
| `desugar` | 70 | 6.9% | ~12 |
| `generate` (codegen) | 116 | 11.4% | ~19 |

**Biggest hotspot**: Inside `enterTrees` → `ClassFinder.scanUserPaths` → `JavacFileManager.pathsAndContainers` → `JavacFileManager$ArchiveContainer.<init>` — **100 samples (10%)**. This is javac's *internal* JAR indexing: it creates `ZipFileSystem` objects for each classpath JAR, reads central directory tables (`ZipFileSystem.initCEN`), walks the ZIP file tree (`Files.walkFileTree`), and builds an in-memory index. This happens inside `JavacFileManager` itself, not in Drools' `MemoryFileManager`.

**Second hotspot**: `Operators.resolveBinary` uses Java Streams API (`ReferencePipeline.findFirst` → `AbstractPipeline.evaluate` → deep call chains) for operator resolution on every `+` in `toString()`.

### ECJ — 984 samples

| Phase | Samples | % | ~ms |
|-------|---------|---|-----|
| `dietParse` (parsing) | 183 | 18.6% | ~6 |
| `buildTypeBindings` | 17 | 1.7% | ~0.5 |
| `completeTypeBindings` | 74 | 7.5% | ~2.3 |
| `analyseCode` | 35 | 3.6% | ~1.1 |
| `generateCode` | 294 | 29.9% | ~9.3 |
| Other (resolve, etc.) | ~361 | ~37% | ~11 |

ECJ's type resolution (`isPackage`) uses `ClassLoader.getResourceAsStream()` — only 14 samples (1.4%). This is a single targeted lookup by fully-qualified class name, not a package scan.

## Root Cause: Architectural Differences

The 5x performance gap at 1000 classes is a fundamental difference between the two compiler engines.

### 1. Type Resolution: Push vs Pull

- **javac**: The `JavaFileManager.list()` API contract requires **enumerating all classes in a package** (push model). This forces `JavacFileManager` to build `ZipFileSystem` objects and index entire JARs upfront. 10% of CPU is spent here.
- **ECJ**: `INameEnvironment.findType()` does **pinpoint lookups by fully-qualified name** (pull model) via `ClassLoader.getResourceAsStream()`. Only 1.4% of CPU.

### 2. Compilation Pipeline

javac has more phases with more AST traversals:
```
parse → initModules → enterTrees → annotate → attribute → flow → desugar → generate
```

ECJ has a more streamlined pipeline:
```
dietParse → buildTypeBindings → completeTypeBindings → process(resolve + analyse + generate)
```

### 3. Internal Implementation

- javac's `Operators.resolveBinary` uses Java Streams API for operator resolution — deep, heavyweight call chains.
- ECJ uses simpler data structures (`HashtableOfType`, `CharArrayCache`) optimized for compiler workloads.

## Conclusion

The performance gap between ECJ and Native is **not** due to how Drools wraps the compilers. API-level optimizations (caching file manager, JAR scans, compiler instance) only account for ~7ms of fixed overhead and don't affect the per-class compilation cost.

The gap is inherent to the compiler architectures:
- javac's `JavaFileManager` API forces expensive package-level enumeration with heavy `ZipFileSystem` infrastructure
- ECJ's demand-driven `INameEnvironment` does efficient single-class lookups
- javac has more compilation phases and uses heavier internal abstractions (Java Streams for operator resolution)

For Drools' use case (compiling many in-memory generated classes), ECJ's architecture is fundamentally better suited.