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

Firstly, I wonder if NativeJavaCompiler uses the native compiler API inefficiently. Claude suggested that
1) Cache StandardJavaFileManager (https://github.com/apache/incubator-kie-drools/commit/1d3e41ca78594b178794870203b5476cb613d3d9)
2) Cache classesInExternalJars (https://github.com/apache/incubator-kie-drools/commit/4c4345825f669897871cebdf277b9fee38d04794)

```
Benchmark                            (compilerType)  (numberOfClasses)  Mode  Cnt    Score    Error  Units
CompilePojoClassesBenchmark.compile          NATIVE                 10  avgt    5   23.145 ±  2.866  ms/op
CompilePojoClassesBenchmark.compile          NATIVE                100  avgt    5   34.248 ±  1.081  ms/op
CompilePojoClassesBenchmark.compile          NATIVE               1000  avgt    5  167.813 ± 18.344  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                 10  avgt    5    0.865 ±  0.030  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE                100  avgt    5    3.330 ±  0.082  ms/op
CompilePojoClassesBenchmark.compile         ECLIPSE               1000  avgt    5   31.225 ±  1.290  ms/op
```

It improved a little initial overhead, but not much. Also caching is not a safe solution in case of reusing the compiler in different settings.
