3) Create KieBase : 

* CanonicalKieModule.createKieBase()
  * CanonicalKieModule.createKiePackages()
    * RuleBuilder.build()
      * Now executes the generated codes (PATTEN_DSL). Finally, it will be org.drools.model.impl.RuleImpl instance
    * KiePackagesBuilder.compileRule()
      * Turns org.drools.model.impl.RuleImpl into org.drools.core.definitions.rule.impl.RuleImpl ... Pattern, LambdaConstraint, LambdaConsequence etc. which are almost final representation of "Rule" definition.