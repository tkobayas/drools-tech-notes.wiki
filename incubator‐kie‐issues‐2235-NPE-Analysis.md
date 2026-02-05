# NullPointerException in BetaNode.getStartTuple() — Root Cause Analysis

## Symptom

Running `DroolsCoreExceptionTest` fails with:

```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "org.drools.core.reteoo.TupleImpl.getSink()" because "lt" is null
    at org.drools.core.reteoo.BetaNode.getStartTuple(BetaNode.java:247)
    at org.drools.core.phreak.PhreakSubnetworkNotExistsNode.insertRight(PhreakSubnetworkNotExistsNode.java:152)
    at org.drools.core.phreak.PhreakSubnetworkNotExistsNode.doSubNetworkNode(PhreakSubnetworkNotExistsNode.java:51)
    at org.drools.core.phreak.PhreakExistsNode.doNode(PhreakExistsNode.java:59)
    ...
```

## Test Case

Two rules using `exists()` with overlapping patterns:

```drl
rule "Rule 1"
no-loop true
    when
        $outputField: TextField(getName()=="outputField")
        TextField(getName()=="field1" && getValue() == "A")
        exists(
            TextField(getName()=="field3" && getValue() == "1")
            && TextField(getName()=="field2" && getValue() == "20")
        )
    then
    end

rule "Rule 2"
no-loop true
    when
        $outputField: TextField(getName()=="outputField")
        exists(
            TextField(getName()=="field1" && getValue() == "A")
            && TextField(getName()=="field3" && getValue() == "1")
            && TextField(getName()=="field2" && getValue() == "20")
        )
    then
    end
```

Rule 1 has `field1` in the main path and `exists(field3 && field2)`.
Rule 2 has `exists(field1 && field3 && field2)`.

## Crash Location

`BetaNode.getStartTuple()` at line 247–248:

```java
// BetaNode.java:237-252
public TupleImpl getStartTuple(TupleImpl lt) {
    LeftTupleSource startTupleSource = ((TupleToObjectNode) rightInput.getParent()).getStartTupleSource();

    // Iterate find start
    while (lt.getIndex() != startTupleSource.getPathIndex()-1) {
        lt = lt.getLeftParent();
    }

    // Now iterate to find peer.
    while (lt.getSink() != this) {
        lt = lt.getPeer();   // <-- lt becomes null here
    }
    // Next iteration: lt.getSink() throws NPE because lt is null

    return lt;
}
```

The while loop iterates through the peer chain looking for a peer whose sink matches the current ExistsNode. When no matching peer exists, `getPeer()` returns `null`, and `getSink()` on `null` throws the NPE.

## Root Cause: Incorrect TupleToObjectNode Sharing

The real bug is in `TupleToObjectNode.equals()` and `hashCode()`, which **do not consider the `startTupleSource` field**:

```java
// TupleToObjectNode.java:249-263
private int calculateHashCode() {
    return this.tupleSource.hashCode() * 17 + ((this.tupleMemoryEnabled) ? 1234 : 4321);
    // ^^^ startTupleSource is NOT included
}

public boolean equals(Object object) {
    if (this == object) {
        return true;
    }
    return ((NetworkNode) object).getType() == NodeTypeEnums.TupleToObjectNode &&
           this.hashCode() == object.hashCode() &&
           this.tupleSource.getId() == ((TupleToObjectNode) object).tupleSource.getId() &&
           this.tupleMemoryEnabled == ((TupleToObjectNode) object).tupleMemoryEnabled;
    // ^^^ startTupleSource is NOT compared
}
```

During RETE network construction, `BuildUtils.attachNode()` (line 87) calls `CompositeLeftTupleSinkAdapter.getMatchingNode()` (line 56), which uses `equals()` to find an existing equivalent node to share:

```java
// CompositeLeftTupleSinkAdapter.java:56-63
public BaseNode getMatchingNode(BaseNode candidate) {
    for (LeftTupleSinkNode sink = this.sinks.getFirst(); sink != null; sink = sink.getNextLeftTupleSinkNode()) {
        if (candidate.equals(sink)) {
            return (BaseNode) sink;
        }
    }
    return null;
}
```

Because `equals()` ignores `startTupleSource`, two TupleToObjectNodes with different subnetwork entry points but the same final `tupleSource` are incorrectly treated as identical and shared.

## How the Two Rules Trigger This

The two rules create a RETE network where subnetworks overlap:

### Rule 1 network structure

```
LIA(outputField) → JoinNode_A(field1=="A") → [SPLIT POINT] → ExistsNode1
                                                                 ↑ right input
                        JoinNode_C(field3=="1") → JoinNode_D(field2=="20") → TTON
```

- Split point: `JoinNode_A`
- TTON.startTupleSource = `JoinNode_C` (first node inside the subnetwork)
- TTON.tupleSource = `JoinNode_D` (last node in the subnetwork)

### Rule 2 network structure

```
LIA(outputField) → [SPLIT POINT] → ExistsNode2
                                       ↑ right input
    JoinNode_A(field1=="A") → JoinNode_C(field3=="1") → JoinNode_D(field2=="20") → TTON
```

- Split point: `LIA(outputField)`
- TTON.startTupleSource = `JoinNode_A` (first node inside the subnetwork)
- TTON.tupleSource = `JoinNode_D` (last node in the subnetwork — same as Rule 1)

`JoinNode_A(field1)` is shared between the main path of Rule 1 and the subnetwork of Rule 2. `JoinNode_C` and `JoinNode_D` are also shared. Therefore both TTONs have the **same `tupleSource`** (`JoinNode_D`) but **different `startTupleSource`** values (`JoinNode_C` vs `JoinNode_A`).

Because `equals()`/`hashCode()` ignore `startTupleSource`, the network builder shares a single TTON, retaining whichever `startTupleSource` was set first (`JoinNode_C`, from Rule 1).

## Why This Causes the NPE

When Rule 2's `ExistsNode2` calls `getStartTuple()`:

1. It reads `startTupleSource` from the shared TTON → gets `JoinNode_C` (Rule 1's value, **wrong** for Rule 2)
2. Walks up the tuple parent chain to `pathIndex = JoinNode_C.pathIndex - 1` → finds the tuple at `JoinNode_A`'s level
3. Searches peers at that level for one with `sink == ExistsNode2`
4. But `ExistsNode2`'s left input comes from `LIA`, not `JoinNode_A` — no peer at `JoinNode_A`'s level has `ExistsNode2` as its sink
5. Peer chain exhausted → `getPeer()` returns `null` → **NPE**

### Confirmed by debug logs

Debug logging added to `BetaNode.getStartTuple()` produces the following output:

**ExistsNode(20) — Rule 1 — succeeds:**

```
getStartTuple called on BetaNode [ExistsNode] (id=20), TTON [TupleToObjectNode] (id=18), startTupleSource [JoinNode] (id=13, pathIndex=2)
  Walking up: lt.index=3, lt.sink=[TupleToObjectNode] (id=18), target pathIndex=1
  Walking up: lt.index=2, lt.sink=[JoinNode] (id=17), target pathIndex=1
  Found start tuple: lt.index=1, lt.sink=[JoinNode] (id=13). Looking for peer with sink == this (id=20)
  Peer: lt.sink=[JoinNode] (id=13) != this (id=20), moving to next peer
  Found matching peer: lt.sink=[ExistsNode] (id=20)
```

- TTON(18) startTupleSource=JoinNode(13) is correct for Rule 1
- Walks up to index 1, peer chain: JoinNode(13) → ExistsNode(20) — match found

**ExistsNode(26) — Rule 2 — fails:**

```
getStartTuple called on BetaNode [ExistsNode] (id=26), TTON [TupleToObjectNode] (id=18), startTupleSource [JoinNode] (id=13, pathIndex=2)
  Walking up: lt.index=3, lt.sink=[TupleToObjectNode] (id=18), target pathIndex=1
  Walking up: lt.index=2, lt.sink=[JoinNode] (id=17), target pathIndex=1
  Found start tuple: lt.index=1, lt.sink=[JoinNode] (id=13). Looking for peer with sink == this (id=26)
  Peer: lt.sink=[JoinNode] (id=13) != this (id=26), moving to next peer
  Peer: lt.sink=[ExistsNode] (id=20) != this (id=26), moving to next peer
  Peer chain exhausted! No peer found with sink == this BetaNode [ExistsNode] (id=26). TTON (id=18) startTupleSource [JoinNode] (id=13) may be wrong.
```

- Same TTON(18) with startTupleSource=JoinNode(13) — **wrong for Rule 2** (should be JoinNode(9))
- Walks up to index 1 (wrong level — should walk to index 0 at LIA level)
- Peer chain at index 1: JoinNode(13) → ExistsNode(20) → **null** — ExistsNode(26) not found because it belongs at index 0

## Fix

`TupleToObjectNode.equals()` and `hashCode()` must include `startTupleSource` to prevent incorrect sharing of subnetworks with different entry points:

```java
private int calculateHashCode() {
    return (this.tupleSource.hashCode() * 17 + ((this.tupleMemoryEnabled) ? 1234 : 4321)) * 31
           + this.startTupleSource.hashCode();
}

public boolean equals(Object object) {
    if (this == object) {
        return true;
    }
    return ((NetworkNode) object).getType() == NodeTypeEnums.TupleToObjectNode &&
           this.hashCode() == object.hashCode() &&
           this.tupleSource.getId() == ((TupleToObjectNode) object).tupleSource.getId() &&
           this.startTupleSource.getId() == ((TupleToObjectNode) object).startTupleSource.getId() &&
           this.tupleMemoryEnabled == ((TupleToObjectNode) object).tupleMemoryEnabled;
}
```

## RETE Network Diagram

```mermaid
graph TD
    OTN3["ObjectTypeNode(3)<br/>TextField"]

    A4["AlphaNode(4)<br/>name == 'outputField'"]
    A6["AlphaNode(6)<br/>name == 'field1'"]
    A10["AlphaNode(10)<br/>name == 'field3'"]
    A14["AlphaNode(14)<br/>name == 'field2'"]

    A7["AlphaNode(7)<br/>value == 'A'"]
    A11["AlphaNode(11)<br/>value == '1'"]
    A15["AlphaNode(15)<br/>value == '20'"]

    LIA5["LIA(5)"]
    RIAN8["RIAN(8)"]
    RIAN12["RIAN(12)"]
    RIAN16["RIAN(16)"]

    JOIN9["JoinNode(9)<br/>outputField + field1"]
    JOIN13["JoinNode(13)<br/>+ field3"]
    JOIN17["JoinNode(17)<br/>+ field2"]

    TTON18["TupleToObjectNode(18)<br/>⚠ SHARED"]

    RIAN19["RIAN(19)"]
    RIAN25["RIAN(25)"]

    EXISTS20["ExistsNode(20)<br/>Rule 1 exists"]
    EXISTS26["ExistsNode(26)<br/>Rule 2 exists"]

    RTN21["RuleTerminalNode(21)<br/>Rule 1"]
    RTN27["RuleTerminalNode(27)<br/>Rule 2"]

    OTN3 --> A4
    OTN3 --> A6
    OTN3 --> A10
    OTN3 --> A14

    A4 --> LIA5
    A6 --> A7
    A10 --> A11
    A14 --> A15

    A7 --> RIAN8
    A11 --> RIAN12
    A15 --> RIAN16

    LIA5 -- left --> JOIN9
    RIAN8 -. right .-> JOIN9

    JOIN9 -- left --> JOIN13
    RIAN12 -. right .-> JOIN13

    JOIN13 -- left --> JOIN17
    RIAN16 -. right .-> JOIN17

    JOIN17 --> TTON18

    TTON18 --> RIAN19
    TTON18 --> RIAN25

    JOIN9 -- "left (split for Rule 1)" --> EXISTS20
    RIAN19 -. right .-> EXISTS20

    LIA5 -- "left (split for Rule 2)" --> EXISTS26
    RIAN25 -. right .-> EXISTS26

    EXISTS20 --> RTN21
    EXISTS26 --> RTN27

    style TTON18 fill:#f66,stroke:#900,stroke-width:3px,color:#fff
    style EXISTS20 fill:#fc9,stroke:#c60
    style EXISTS26 fill:#fc9,stroke:#c60
    style RTN21 fill:#9c6,stroke:#360
    style RTN27 fill:#9c6,stroke:#360
```

**Legend:**
- Solid lines = left inputs
- Dotted lines = right inputs
- **Red node TTON(18)** = the incorrectly shared TupleToObjectNode (root cause)
- Rule 1 split at JoinNode(9): subnetwork is JoinNode(13) → JoinNode(17) → TTON(18) → RIAN(19)
- Rule 2 split at LIA(5): subnetwork is JoinNode(9) → JoinNode(13) → JoinNode(17) → TTON(18) → RIAN(25)
- Both ExistsNodes receive their right input from the same TTON(18), which can only hold one `startTupleSource`

## RETE Network Diagram (After Fix)

After including `startTupleSource` in `TupleToObjectNode.equals()`/`hashCode()`, the two subnetworks
correctly get separate TupleToObjectNodes: TTON(18) for Rule 1 and TTON(25) for Rule 2.

```mermaid
graph TD
    OTN3["ObjectTypeNode(3)<br/>TextField"]

    A4["AlphaNode(4)<br/>name == 'outputField'"]
    A6["AlphaNode(6)<br/>name == 'field1'"]
    A10["AlphaNode(10)<br/>name == 'field3'"]
    A14["AlphaNode(14)<br/>name == 'field2'"]

    A7["AlphaNode(7)<br/>value == 'A'"]
    A11["AlphaNode(11)<br/>value == '1'"]
    A15["AlphaNode(15)<br/>value == '20'"]

    LIA5["LIA(5)"]
    RIAN8["RIAN(8)"]
    RIAN12["RIAN(12)"]
    RIAN16["RIAN(16)"]

    JOIN9["JoinNode(9)<br/>outputField + field1"]
    JOIN13["JoinNode(13)<br/>+ field3"]
    JOIN17["JoinNode(17)<br/>+ field2"]

    TTON18["TupleToObjectNode(18)<br/>startTupleSource=JoinNode(13)"]
    TTON25["TupleToObjectNode(25)<br/>startTupleSource=JoinNode(9)"]

    RIAN19["RIAN(19)"]
    RIAN26["RIAN(26)"]

    EXISTS20["ExistsNode(20)<br/>Rule 1 exists"]
    EXISTS27["ExistsNode(27)<br/>Rule 2 exists"]

    RTN21["RuleTerminalNode(21)<br/>Rule 1"]
    RTN28["RuleTerminalNode(28)<br/>Rule 2"]

    OTN3 --> A4
    OTN3 --> A6
    OTN3 --> A10
    OTN3 --> A14

    A4 --> LIA5
    A6 --> A7
    A10 --> A11
    A14 --> A15

    A7 --> RIAN8
    A11 --> RIAN12
    A15 --> RIAN16

    LIA5 -- left --> JOIN9
    RIAN8 -. right .-> JOIN9

    JOIN9 -- left --> JOIN13
    RIAN12 -. right .-> JOIN13

    JOIN13 -- left --> JOIN17
    RIAN16 -. right .-> JOIN17

    JOIN17 --> TTON18
    JOIN17 --> TTON25

    TTON18 --> RIAN19
    TTON25 --> RIAN26

    JOIN9 -- "left (split for Rule 1)" --> EXISTS20
    RIAN19 -. right .-> EXISTS20

    LIA5 -- "left (split for Rule 2)" --> EXISTS27
    RIAN26 -. right .-> EXISTS27

    EXISTS20 --> RTN21
    EXISTS27 --> RTN28

    style TTON18 fill:#69c,stroke:#036,stroke-width:2px,color:#fff
    style TTON25 fill:#69c,stroke:#036,stroke-width:2px,color:#fff
    style EXISTS20 fill:#fc9,stroke:#c60
    style EXISTS27 fill:#fc9,stroke:#c60
    style RTN21 fill:#9c6,stroke:#360
    style RTN28 fill:#9c6,stroke:#360
```

**Key difference from the buggy network:**
- JoinNode(17) now has **two separate** TupleToObjectNode children:
  - **TTON(18)** with `startTupleSource=JoinNode(13)` → RIAN(19) → ExistsNode(20) for Rule 1
  - **TTON(25)** with `startTupleSource=JoinNode(9)` → RIAN(26) → ExistsNode(27) for Rule 2
- Each ExistsNode's `getStartTuple()` now reads the correct `startTupleSource` for its own subnetwork
