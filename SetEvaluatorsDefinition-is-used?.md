https://github.com/apache/incubator-kie-drools/blob/main/drools-mvel/src/main/java/org/drools/mvel/evaluators/SetEvaluatorsDefinition.java

SetEvaluatorsDefinition has various inner classes that implement `BaseEvaluator`, so it seems to be used when some operators (e.g. `contains`, `memberOf`) are evaluated.

However, when debugging `ContainsTest` or `MemberOfTest`, these classes are not used. In reality, MVEL supports `contains` by itself, so the constraint is evaluated directly by MVEL. `memberOf` is rewritten with `contains` + left/right operands inverse (See `DescDumper.processRestriction` https://github.com/apache/incubator-kie-drools/blob/main/drools-compiler/src/main/java/org/drools/compiler/lang/DescrDumper.java#L473-L484).

Probably MatchesEvaluatorsDefinition , too.