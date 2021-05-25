3) Create KieBase : org.drools.model.impl.RuleImpl -> org.drools.core.definitions.rule.impl.RuleImpl

* CanonicalKieModule.createKieBase()
  * CanonicalKieModule.createKiePackages()
  * KiePackagesBuilder.compileRule()
    * Now turns into internal instances (Pattern, LambdaConstraint, LambdaConsequence etc.) which are almost final representation of "Rule" elements.