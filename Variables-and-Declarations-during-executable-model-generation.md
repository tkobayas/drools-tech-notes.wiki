### `RuleContext` fields
* `Map<String, DeclarationSpec> allDeclarations`
* `Map<String, DeclarationSpec> scopedDeclarations`
    * key : DeclarationSpec.bindingId e.g. $p
    * value : DeclarationSpec
    * Basically, allDeclarations and scopedDeclarations have the same entries.
* `Map<String, String> definedVars`
    * key : var name (simple name)
    * value : bindingId (var name + currentScope.id) e.g. "$p_1_sCoPe"
* Scope currentScope
    * Scope.id is like "_1_sCoPe". scopeCounter is just incremented