2) Build All
* `KieBuilder kieBuilder = ks.newKieBuilder(kfs).buildAll( ExecutableModelProject.class);`
  * KieBuilderImpl.buildAll()
    * It uses CanonicalModelKieProject as kProject to build
    * Then produces CanonicalKieModule


3) Create KieBase

* CanonicalKieModule.createKieBase()
  * CanonicalKieModule.createKiePackages()
    * RuleBuilder.build()
      * Now executes the generated codes (PATTEN_DSL). Finally, it will be org.drools.model.impl.RuleImpl instance which contains View,  Condition, Consequence etc. which are still "model" representation
    * KiePackagesBuilder.compileRule()
      * Turns org.drools.model.impl.RuleImpl into org.drools.core.definitions.rule.impl.RuleImpl, which contains Pattern, LambdaConstraint, LambdaConsequence etc. which are almost final representation of "Rule" definition.
  * KieBaseBuilder.createKieBase()
    * KnowledgeBaseImpl.addPackages()
      * ReteooBuilder.addRule()
        * Now creates Rete network (AlphaNode etc.)