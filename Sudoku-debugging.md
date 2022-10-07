- Sudoku example doesn't work since 7.60.0.Final
    - Even with "Simple" game, pressing "step" works only once (Add `Cell [8,4]: 1`). Second "step" produces the same log `set cell [8,4]: 1` and don't proceed. rule "set a value" is just fired again because the same RuleTerminalNodeLeftTuple is just updated.

Then, how 7.59.0.Final was working?
- Press "step"
    - When rule "set a value" is fired, `Cell [8,4]: ` is modified.
    - `PropagationEntry.Update.execute` detaches handle's `linkedTuples`. They are `rightTupleImpl`s belong to each BetaNodes. (so keeps the relations since `Cell [8,4]` value is null)
    - `ObjetTypeNode.modifyObject` propagates the modification to sink nodes.
    - `JoinNode(BetaNode).modifyObject` calls `doDeleteRightTuple` for other JoinNodes so `rightTupleImpl` will be deleted later (2nd step).
    - Only one rightTuple (which has the same `rightInputOtnId`) is passed to `doUpdateRightTuple`.
    - `CellRow:Row 8` is also added to deleteFirst
- 2nd "step"
    - In `PhreakJoinNode`, `srcRightTuples` has `Deleted: ... .Cell:[8,4]: 1` so `RuleTerminalNodeLeftTuple` for "set a value" is finally deleted. "set a value" is not fired.
    - Then, rule "eliminate a value from Cell" is evaluated and fired.

7.60.0.Final
- Press "step"
    - When rule "set a value" is fired, `Cell [8,4]: ` is modified.
    - In `PropagationEntry.Update.execute`, handle's `linkedTuples` doens't contain any `rightTupleImpl`. We use a new handle?? (debug handle creation...)