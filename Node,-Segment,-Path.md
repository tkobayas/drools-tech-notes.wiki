https://kie.apache.org/docs/10.0.x/drools/drools/rule-engine/index.html#phreak-rule-evaluation-con_rule-engine

- Node : Node in Rete network.
    - ObjectTypeNode : Entry point for a Type (e.g. `Person`)
    - AlphaNode : Constraint in Pattern (e.g. `age > 18`)
    - JoinNode : Join 2 inputs (e.g. `Person` and `Cheese` in the same LHS)
    - ExistsNode : `exists`
    - NotNode : `not`
    - FromNode : `from`
    - AccumulateNode : `accumulate`
    - LeftInputAdaptorNode : an adaptor to make a node as a left-input to the next beta node
    - RightInputAdaptorNode : an adaptor to make a subnetwork as a right-input to the next beta node
    - RuleTerminalNode : End point which means a Rule is matched
    - ...
- Segment : a set of Nodes, which forms a segment in Rete network (e.g. [JoinNode -> RuleTerminalNode]). ObjectTypeNode/AlphaNode are not included.
- Path : a path to a rule, containing one or more segments

- NodeMemory : Stores state of the node. e.g. leftTuples (facts from left-input) and rightTuples (facts from right-input) in JoinNode
- SegmentMemory : Knows NodeMemories in the segment. Manage linkedNodeMask to check if all nodes in the segment are linked
- PathMemory : Knows SegmentMemories in the path. Manage linkedSegmentMask to check if all segments in the path are linked

## What is linkNode?
linkNode means "The Node is ready for evaluation." 

for example, with rules like this:
```
ule R1 when
  $p : Person(name == "Mario")
  $c : Cheese(type == "stilton", price == $p.age)
then
end
rule R2 when
  $p : Person(name == "Mario")
  $c : Cheese(type == "cheddar", price == $p.age)
then
end
```
```
[EntryPointNode(1) EntryPoint::DEFAULT ]
    [ObjectTypeNode(6)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.modelcompiler.domain.Cheese] expiration=-1ms ]
        [AlphaNode(7) constraint=type == "stilton"]
            [JoinNode(8) - [ClassObjectType class=org.drools.modelcompiler.domain.Cheese]]
                [RuleTerminalNode(9): rule=R1]
        [AlphaNode(10) constraint=type == "cheddar"]
            [JoinNode(11) - [ClassObjectType class=org.drools.modelcompiler.domain.Cheese]]
                [RuleTerminalNode(12): rule=R2]
    [ObjectTypeNode(2)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.core.reteoo.InitialFactImpl] expiration=-1ms ]
    [ObjectTypeNode(3)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.modelcompiler.domain.Person] expiration=-1ms ]
        [AlphaNode(4) constraint=name == "Mario"]
            [LeftInputAdapterNode(5)]
                [JoinNode(8) - [ClassObjectType class=org.drools.modelcompiler.domain.Cheese]]
                [JoinNode(11) - [ClassObjectType class=org.drools.modelcompiler.domain.Cheese]]
```
When Person("Mario") is inserted, [LeftInputAdapterNode(5)] will be linked. When Cheese("stilton") is inserted, [JoinNode(8)] will be linked. At this stage, `price == $p.age` is not yet evaluated. "The node is ready, so is linked." Then [LeftInputAdapterNode(5)]'s segment is linked. [JoinNode(8)][RuleTerminalNode(9)]'s segment is linked. Finally rule `R1` is linked (not yet matched). When a rule is linked, `RuleNetworkEvaluator.evaluateNetwork()` is executed for the rule along with its Path (e.g. `R1`'s Path), so finally nodes in the path are evaluated and it results in "R1 is matched or not". `evaluateNetwork()` evaluates all relevant facts at once (not looping per fact). If the inserted fact doesn't match AlphaNode's constraint (e.g. `name == "Mario"`, `type == "cheddar"`), the fact will not trigger the next node's link.

