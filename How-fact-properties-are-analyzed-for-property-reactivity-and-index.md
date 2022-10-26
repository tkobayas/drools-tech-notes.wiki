### Non exec-model
* property reactivity
    * **Mask:** `ClassUtils.getAccessibleProperties()` を使い、`AlphaNode.calculateDeclaredMask()` で `AlphaNode.declaredMask` が計算される
    * **React:** `AsmUtil.parseModifiedProperties()` -> `modificationMask` は `ClassUtils.getAccessibleProperties()` 内の index に依存する
* index
    * `ClassFieldAccessorFactory.getClassFieldReader()` -> `ClassFieldInspectorImpl.processClassWithoutByteCode()` で index 含め保持される 
### exec-model
* property reactivity
    * **Mask:** `ClassUtils.getAccessibleProperties()` -> `SingleDrlxParseSuccess.reactOnProperties` になる -> `D.reactOn("name")` -> `ReactivitySpecs(DomainClassMetadata metadata, String... props)` -> `BitMaskUtil.calculatePatternMask()` は metadata.getPropertyIndex に依存する。その後、`AlphaNode.calculateDeclaredMask()` -> `LambdaConstraint.getListenedPropertyMask()` 経由で `AlphaNode.declaredMask` になる
    * **React:** `Consequence.rewriteRHS()` -> `Consequence.findModifiedProperties()` -> mask 作成 -> `LambdaConsequence` に入る
* index
    *  `D.alphaIndexedBy(..., ..., xxx_Metadata_INSTANCE.getPropertyIndex("age"), ...)` -> `ConstraintEvaluator.constraint.index` -> `LambdaReadAccessor.index` よって metadata.getPropertyIndex に依存する