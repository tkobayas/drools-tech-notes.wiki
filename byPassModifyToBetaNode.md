As of 2025/08/20 main branch (= after 10.1.0):

`AlphaNode`
```java
    public void modifyObject(final InternalFactHandle factHandle,
                             final ModifyPreviousTuples modifyPreviousTuples,
                             final PropagationContext context,
                             final ReteEvaluator reteEvaluator) {
        if (context.getModificationMask().intersects(inferredMask)) {

            if (this.constraint.isAllowed(factHandle, reteEvaluator)) {
                this.sink.propagateModifyObject(factHandle,
                        modifyPreviousTuples,
                        context,
                        reteEvaluator);
            }
        } else {
            byPassModifyToBetaNode(factHandle, modifyPreviousTuples, context, reteEvaluator);
        }
    }
```

For example, we have a rule like this
```
rule R1
    when
        $p : Person( name == "Paul" )
    then
        modify( $p ) { setAge(10) }
end
rule R2
    when
        String( )
        $p : Person( name == "John")
    then
        list.add("R2 : " + $p.getName());
end
```
Rete is
```
    [ObjectTypeNode(3)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.model.codegen.execmodel.domain.Person] expiration=-1ms ]
        [AlphaNode(4) constraint=name == "Paul"]
            [AlphaTerminalNode(5)]
                [RuleTerminalNode(6): rule=R1]
        [AlphaNode(9) constraint=name == "John"]
            [JoinNode(10) - [ClassObjectType class=org.drools.model.codegen.execmodel.domain.Person]]
                [RuleTerminalNode(11): rule=R2]
    [ObjectTypeNode(7)::EntryPoint::DEFAULT objectType=[ClassObjectType class=java.lang.String] expiration=-1ms ]
        [LeftInputAdapterNode(8)]
            [JoinNode(10) - [ClassObjectType class=org.drools.model.codegen.execmodel.domain.Person]]
```

Test code:
```java
        ksession.insert("go");
        ksession.insert(new Person("Paul", 20));
        ksession.fireAllRules();
```

When `$p` is updated, it goes through `AlphaNode.modifyObject`. Updating `age` means that it doesn't trigger property reactivity of AlphaNode(4) `name == "Paul"` and AlphaNode(9) `name == "John"`. So `context.getModificationMask().intersects(inferredMask)` is `false`. It goes to `byPassModifyToBetaNode` regardless whether the `Person` passes the constraint `name == "Paul"` / `name == "John"` or not.

For AlphaTerminalNode, it checks the modificationMask with inferredMask. If it doesn't intersect (= doesn't trigger property reactivity), the tuple doesn't go further.
```java
    @Override
    public void modifyObject(InternalFactHandle factHandle, ModifyPreviousTuples modifyPreviousTuples, PropagationContext context, ReteEvaluator reteEvaluator) { 
    ...
                if ( context.getModificationMask().intersects( rtn.getLeftInferredMask() ) ) {
                    leftTuple = TupleFactory.createLeftTuple( rtn, factHandle, true );
                    leftTuple.setPropagationContext( context );
                    PhreakRuleTerminalNode.doLeftTupleInsert( rtn, executor, activationsManager, agendaItem, (RuleTerminalNodeLeftTuple) leftTuple );
                }
    ...
    }
```

For JoinNode(BetaNode), it checks the modificationMask with rightInferredMask. If it doesn't intersect (= doesn't trigger property reactivity), the tuple doesn't go further.
```java
    public void modifyObject(InternalFactHandle factHandle, ModifyPreviousTuples modifyPreviousTuples, PropagationContext context, ReteEvaluator reteEvaluator) {
        ....

        if ( rightTuple != null && rightTuple.getInputOtnId().equals(getRightInputOtnId()) ) {
            modifyPreviousTuples.removeRightTuple(partitionId);
            rightTuple.reAdd();
            if ( context.getModificationMask().intersects(getRightInferredMask()) ) {
                // RightTuple previously existed, so continue as modify
                rightTuple.setPropagationContext( context );  // only update, if the mask intersects

                BetaMemory bm = getBetaMemory(this, reteEvaluator);
                rightTuple.setPropagationContext( context );
                doUpdateRightTuple(rightTuple, reteEvaluator, bm);
            } else if (rightTuple.getMemory() != null) {
                reorderRightTuple(reteEvaluator, rightTuple);
            }
        } else {
            if ( context.getModificationMask().intersects(getRightInferredMask()) ) {
                // RightTuple does not exist for this node, so create and continue as assert
                assertObject( factHandle, context, reteEvaluator );
            }
        }
    }
``` 