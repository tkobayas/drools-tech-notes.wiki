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