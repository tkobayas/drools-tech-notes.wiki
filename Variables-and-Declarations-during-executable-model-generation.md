### `RuleContext` fields
* `Map<String, DeclarationSpec> allDeclarations`
* `Map<String, DeclarationSpec> scopedDeclarations`
* `Map<String, String> definedVars`
    * key : var name (simple name)
    * value : bindingId (var name + currentScope.id) e.g. "$p_1_sCoPe"
* Scope currentScope
    * Scope.id is like "_1_sCoPe". scopeCounter is just incremented