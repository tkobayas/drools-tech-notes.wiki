### `RuleContext` fields
example DRL
```
rule X when
  accumulate ( $p: Person ( getName().startsWith("M") );
                $sum : sum($p.getAge())
              ) 
```
* Scope currentScope
    * currentScope.id is like "_1_sCoPe". scopeCounter is just incremented
    * currentScope.vars : var name (simple name. e.g. $p) is added

* `Map<String, String> definedVars`
    * key : var name (simple name. e.g. $p)
    * value : bindingId (var name + currentScope.id) e.g. $p_1_sCoPe

* `Map<String, DeclarationSpec> allDeclarations`
* `Map<String, DeclarationSpec> scopedDeclarations`
    * key : DeclarationSpec.bindingId e.g. $p_1_sCoPe
    * value : DeclarationSpec
    * Basically, allDeclarations and scopedDeclarations have the same entries.
