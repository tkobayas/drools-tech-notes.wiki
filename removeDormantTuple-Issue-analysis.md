# NPE in RuleExecutor.removeDormantTuple — Root Cause Analysis

## Issue

`NullPointerException` in `LinkedList.remove()` called from `RuleExecutor.removeDormantTuple`, introduced by PR #5821 (KIE-1064). Fixed symptomatically by PR #6707.

```
Caused by: java.lang.NullPointerException:
  Cannot invoke "org.drools.core.util.DoubleLinkedEntry.setNext(org.drools.core.util.SingleLinkedEntry)"
  because the return value of "org.drools.core.util.DoubleLinkedEntry.getPrevious()" is null
    at org.drools.core.util.LinkedList.remove(LinkedList.java:178)
    at org.drools.core.phreak.RuleExecutor.removeDormantTuple(RuleExecutor.java:318)
    at org.drools.core.phreak.RuleExecutor.modifyActiveTuple(RuleExecutor.java:338)
    at org.drools.core.phreak.PhreakRuleTerminalNode.doLeftTupleUpdate(PhreakRuleTerminalNode.java:224)
```

## Data structures

`RuleExecutor` maintains two lists per rule:

```java
private final TupleList            activeMatches;    // queued, not yet fired
private final LinkedList<TupleImpl> dormantMatches;  // already fired, kept for cancellation
```

Both are **intrusive linked lists sharing the same `previous`/`next` pointers** on `TupleImpl` (fields at TupleImpl.java:53-54). A tuple can only be in one list at a time. The `memory` field distinguishes them: `getMemory() != null` means active; `null` means dormant or orphan.

`LinkedList.remove()` assumes the node is in the list:

```java
public void remove(final T node) {
    if (this.firstNode == node) {
        removeFirst();
    } else if (this.lastNode == node) {
        removeLast();
    } else {
        node.getPrevious().setNext(node.getNext());   // NPE when previous is null
        node.getNext().setPrevious(node.getPrevious());
        this.size--;
        node.setPrevious(null);
        node.setNext(null);
    }
}
```

When a tuple is not the first node, not the last node, and has `previous == null`, it is not in any list — it is an **orphan**.

## Normal tuple lifecycle

```
INSERT (doLeftTupleInsert)
  → addActiveTuple: tuple enters activeMatches

FIRE (getNextTuple in fire loop)
  → activeMatches.removeFirst + addDormantTuple: tuple moves to dormantMatches

UPDATE (doLeftTupleUpdate, when !isQueued)
  → modifyActiveTuple: removeDormantTuple + addActiveTuple: tuple moves back to activeMatches

DELETE (doLeftDelete)
  → if in active (getMemory != null): removeActiveTuple
  → if in dormant (stagedType == DELETE, !isQueued): removeDormantTuple
```

## Orphan-creation paths

A tuple becomes an orphan when it is not in `activeMatches`, not in `dormantMatches`, but still linked as a child at the join node level (so it can still receive UPDATEs). There are two distinct paths.

### Path 1: `doLeftTupleInsert` early return (no-loop / lock-on-active)

`doLeftTupleInsert` (PhreakRuleTerminalNode.java:102) has two early-return branches that skip adding the tuple to any RuleExecutor list:

```java
public static void doLeftTupleInsert(..., RuleTerminalNodeLeftTuple leftTuple) {
    // ...
    PropagationContext pctx = leftTuple.findMostRecentPropagationContext();
    if (rtnNode.getRule().isNoLoop() && sameRules(rtnNode, pctx.getTerminalNodeOrigin())) {
        return;                          // ← ORPHAN: not added to active or dormant
    }
    // ...
    if (rtnNode.getRule().isLockOnActive() && ...) {
        if (blockedByLockOnActive(...)) {
            return;                      // ← ORPHAN: not added to active or dormant
        }
    }
    // ...
    executor.addActiveTuple(leftTuple);  // normal path
}
```

The tuple was created by the join node (`insertChildLeftTuple` in PhreakJoinNode) and linked as a child of its left parent. When the terminal node skips it, the tuple remains linked at the join node — it just never enters any RuleExecutor list. After the `doLeftInserts` loop calls `leftTuple.clearStaged()`, the tuple is an orphan with `stagedType == NONE`, `isQueued == false`, `memory == null`, `previous == null`, `next == null`.

**This is the most likely root cause for the "rule extends" and plain `no-loop` scenarios.** Every rule in the example DRL uses `no-loop true`.

### Path 2: `removeActiveTuple` with `stagedType == DELETE`

`RuleExecutor.removeActiveTuple` (RuleExecutor.java:338):

```java
public void removeActiveTuple(RuleTerminalNodeLeftTuple tuple) {
    tuple.setQueued(false);
    activeMatches.remove(tuple);              // TupleList.remove calls clear(): nulls previous/next/memory
    if (tuple.getStagedType() != Tuple.DELETE) {
        addDormantTuple(tuple);
    }
    // When stagedType == DELETE → NOT added to dormant → ORPHAN
    if (queue != null) {
        removeQueuedLeftTuple(tuple);
    }
}
```

When `stagedType == DELETE`, the tuple is removed from active and intentionally not added to dormant. After this call: `previous == null`, `next == null`, `memory == null`. The tuple is an orphan. This path is relevant to the TMS scenario described later.

## The NPE triggers

The NPE occurs when `removeDormantTuple` is called on an orphan tuple. There are two code paths that trigger it.

### Via UPDATE: `modifyActiveTuple` on an orphan

`modifyActiveTuple` unconditionally calls `removeDormantTuple`:

```java
public void modifyActiveTuple(RuleTerminalNodeLeftTuple tuple) {
    removeDormantTuple(tuple);   // assumes tuple IS in dormantMatches
    addActiveTuple(tuple);
}
```

If the tuple is an orphan, `dormantMatches.remove(tuple)` hits the middle branch of `LinkedList.remove()` with `previous == null` → NPE.

### Via DELETE: `doLeftDelete` on an orphan

`doLeftDelete` also calls `removeDormantTuple` when the tuple is not in active:

```java
if (leftTuple.getMemory() != null) {
    executor.removeActiveTuple(leftTuple);
} else if (leftTuple.getStagedType() == Tuple.DELETE && !leftTuple.isQueued()) {
    executor.removeDormantTuple(leftTuple);   // assumes dormant, but could be orphan → NPE
}
```

This path is triggered when a rule retracts a fact that the orphan depends on, propagating a LEFT DELETE through the join node to the orphan.

## Two blocking mechanisms (NOT the same)

There are two separate blocking concepts in Drools. Understanding the distinction is critical for narrowing down reproduction scenarios.

### 1. NOT/EXISTS node blocking (Rete network level)

- Fields: `TupleImpl.blocker` (RightTuple), `blockedPrevious`/`blockedNext` (LeftTuple pointers)
- Used by: `PhreakNotNode` and `PhreakExistsNode`
- Operates on: intermediate tuples at beta nodes
- Does NOT involve terminal node tuples or `RuleExecutor` lists

### 2. TMS / Declarative Agenda blocking (terminal node level)

- Fields: `TruthMaintenanceSystemRuleTerminalNodeLeftTuple.blockers` (LinkedList\<SimpleMode\>) and `.blocked` (LinkedList\<LogicalDependency\>)
- Separate fields defined only in the TMS subclass, not in `TupleImpl`
- Populated **only** by explicit `blockMatch()` calls in rule consequences (`kcontext.blockMatch(act)` or `drools.blockMatch(act)`), which is a declarative agenda feature

### Key implication

Although `drools-tms` is a transitive dependency of `drools-engine-classic` and the `TruthMaintenanceSystemAgendaComponentFactory` is registered via SPI (`META-INF/services/org.drools.core.reteoo.AgendaComponentFactory`), meaning **every terminal tuple is a `TruthMaintenanceSystemRuleTerminalNodeLeftTuple`** regardless of whether the DRL uses TMS features — the `blocked`/`blockers` fields remain `null` unless `blockMatch()` is explicitly called. Without `insertLogical`, `blockMatch`, or declarative agenda, `removeAllBlockersAndBlocked` is a complete no-op.

This means the TMS scenario described below explains only the `insertLogical` / declarative-agenda case. The "rule extends" case reported in the issue must involve a **different, unidentified code path** to orphan the tuple.

## Confirmed root cause path: TMS `cancelActivation` interaction

This path requires TMS blocking (declarative agenda or `blockMatch` calls) to be active.

### The call chain

`doLeftDelete` (PhreakRuleTerminalNode.java:272):

```java
public static void doLeftDelete(..., RuleTerminalNodeLeftTuple leftTuple) {
    leftTuple.setMatched(false);
    leftTuple.cancelActivation(activationsManager);   // ← side effects!

    if (leftTuple.getMemory() != null) {
        executor.removeActiveTuple(leftTuple);
    } else if (leftTuple.getStagedType() == Tuple.DELETE && !leftTuple.isQueued()) {
        executor.removeDormantTuple(leftTuple);
    }
    leftTuple.setContextObject(null);
}
```

With TMS on the classpath, `cancelActivation` is overridden in `TruthMaintenanceSystemRuleTerminalNodeLeftTuple` (drools-tms):

```java
@Override
public void cancelActivation(ActivationsManager activationsManager) {
    removeAllBlockersAndBlocked(activationsManager);   // ← can move OTHER tuples!
    super.cancelActivation(activationsManager);
    TruthMaintenanceSystemImpl.removeLogicalDependencies(this);
}
```

`removeAllBlockersAndBlocked` unblocks tuples that were blocked by the current tuple:

```java
if (this.blocked != null) {
    for (LogicalDependency<SimpleMode> dep = blocked.getFirst(); dep != null; ) {
        LogicalDependency<SimpleMode> tmp = dep.getNext();
        removeBlocked(dep);
        TruthMaintenanceSystemRuleTerminalNodeLeftTuple justified = dep.getJustified();
        if (justified.getBlockers().isEmpty() && justified.isActive()) {
            activationsManager.stageLeftTuple(justified.getRuleAgendaItem(), justified);
        }
        dep = tmp;
    }
}
```

**But**: `this.blocked` is only non-null when `blockMatch()` was previously called. Without declarative agenda or explicit `blockMatch` calls, this loop body never executes.

`stageLeftTuple` (ActivationsManager.java:92) calls:

```java
default void stageLeftTuple(RuleAgendaItem ruleAgendaItem, InternalMatch justified) {
    if (!ruleAgendaItem.isQueued()) {
        ruleAgendaItem.getRuleExecutor().getPathMemory().queueRuleAgendaItem();
    }
    ruleAgendaItem.getRuleExecutor().modifyActiveTuple((RuleTerminalNodeLeftTuple) justified.getTuple());
}
```

A second path exists via `cancelRemainingPreviousLogicalDependencies()` (called from `knowledgeHelper.reset()` after consequence execution), which also calls `stageLeftTuple` for previously blocked tuples.

### The scenario (requires TMS blocking)

1. **Tuple A** blocks **Tuple B** via `blockMatch()` (both can be for the same rule / same `RuleExecutor`).
2. Both are in `dormantMatches` (both were fired previously).
3. A fact change creates a DELETE for both A and B (both appear in the delete staging list).
4. `doNode` calls `doLeftDeletes`, which iterates the delete staging list:

**Processing A:**
  - `A.cancelActivation()` → `removeAllBlockersAndBlocked(A)` → B is unblocked
  - `stageLeftTuple(B)` → `modifyActiveTuple(B)`:
    - `removeDormantTuple(B)` — success, B was in dormant
    - `addActiveTuple(B)` — B is now in `activeMatches`
  - Back in `doLeftDelete(A)`: `A.getMemory() == null`, `stagedType == DELETE`, `!isQueued()` → `removeDormantTuple(A)` — success

**Processing B:**
  - `B.cancelActivation()` — B has no blocked tuples, no side effects
  - `B.getMemory() != null` (B is in active from step above) → `removeActiveTuple(B)`
  - `removeActiveTuple`: `activeMatches.remove(B)`, `stagedType == DELETE` → B is **NOT added to dormant** → **B is orphan**

5. A subsequent fact modification triggers an UPDATE for B at the terminal node.
6. `doLeftTupleUpdate` → `!B.isQueued()` (true, orphan) → `modifyActiveTuple(B)` → `removeDormantTuple(B)` → **NPE**.

## Root cause path for no-loop / rule-extends scenarios (no TMS required)

This path does not require TMS, `insertLogical`, `blockMatch`, or declarative agenda. It requires only `no-loop true` (or `lock-on-active true`) and cross-rule fact modifications.

### The scenario

Consider two rules R1 and R2, where R1 has `no-loop true`. R1's consequence inserts a fact that would create a new match for R1 itself.

1. **R1 fires.** `getNextTuple()` moves R1's original tuple from active to dormant. R1's consequence inserts a new fact (e.g., a new DataContainer via `insert()`).

2. **Network re-evaluation.** The inserted fact propagates through the Rete network. At R1's join node, the new fact matches a right-side tuple, so `insertChildLeftTuple` creates a new child tuple **T** and stages it as INSERT for R1's terminal node.

3. **`doLeftTupleInsert(T)` at R1's terminal node.** The no-loop check (PhreakRuleTerminalNode.java:115) sees the propagation context originated from R1 → `return`. **T is not added to active or dormant.** But T remains linked as a child at the join node.

4. **`clearStaged()`** is called in the `doLeftInserts` loop (line 88). T now has `stagedType == NONE`, `isQueued == false`, `memory == null`. **T is an orphan.**

5. **R2 fires** (or any other rule) and modifies or retracts a fact that R1's join node also depends on. This triggers a left or right UPDATE at R1's join node.

6. **R1's join node re-evaluates.** It finds existing child T (still linked from step 2). The constraints still match, so `updateChildLeftTuple(T)` is called (PhreakJoinNode.java:268), staging T as UPDATE for R1's terminal node.

7. **`doLeftTupleUpdate(T)` at R1's terminal node.** The no-loop check (line 203-206) evaluates `findMostRecentPropagationContext()` — the propagation originated from **R2**, not R1. So `blocked = false`.

8. **`!T.isQueued()`** is true (T was never queued). Code reaches line 234: **`executor.modifyActiveTuple(T)`** → **`removeDormantTuple(T)`** → **NPE.** T was never in `dormantMatches`.

### Why this matches the reported scenarios

- **"rule extends" scenario**: Rule inheritance creates shared Rete nodes. When a parent rule fires and inserts facts, child rules sharing the same join nodes easily create new matches that get blocked by no-loop. A sibling or parent rule modifying a shared fact then triggers the UPDATE on the orphaned tuple.

- **Every rule in the example DRL uses `no-loop true`**, and the consequences insert new DataContainer/BaseDataContainer/ResourceContainer objects that re-enter the same join nodes. Cross-rule interactions (R1 inserts, R2 retracts) naturally create the UPDATE-after-orphan sequence.

- Unlike the TMS path, this requires **no special DRL features** beyond the very common `no-loop true`.

## The symptom fix (PR #6707)

```java
if (tuple.getPrevious() != null || dormantMatches.getFirst() == tuple) {
    dormantMatches.remove(tuple);
}
```

This is an O(1) guard that detects orphans and skips the remove. If `previous != null`, the tuple is linked in some list (middle or end). If `previous == null`, the only valid case is being the first element — checked via `dormantMatches.getFirst() == tuple`. Otherwise it is an orphan and the remove is skipped.

### Limitation

This prevents the NPE but does not address the root cause. The orphan tuple is silently leaked (not in any list, not garbage-collected until the session is disposed). A debug log was added in the final version of the PR to aid future diagnosis.

## The implicit state problem

The root cause of all these NPEs is that a tuple's list membership is inferred from indirect signals rather than tracked explicitly:

```
State        | memory  | isQueued | previous/next     | How determined
-------------|---------|----------|-------------------|---------------------------
NONE         | null    | false    | null/null         | never added, or fully removed
ACTIVE       | non-null| true     | linked in active  | addActiveTuple
DORMANT      | null    | false    | linked in dormant | getNextTuple / removeActiveTuple
ORPHAN (bug) | null    | false    | null/null         | doLeftTupleInsert early return
```

**DORMANT and ORPHAN are indistinguishable** — both have `memory == null`, `isQueued == false`, `previous == null`. The code uses `!isQueued()` as a proxy for "in dormant", which is wrong for orphans.

Note: "dormant" does not strictly mean "already fired". The `activationsFilter` paths in `doLeftTupleInsert` (line 136) and `doLeftTupleUpdate` (line 215) already use `addDormantTuple` for tuples that were **never fired** — they're parked in dormant to prevent firing during session deserialization. So `dormantMatches` is already used as a general "tracked but not active" list.

## Reproducers

Four reproducer tests are in `RemoveDormantTupleNPETest.java` (drools-test-coverage/test-compiler-integration):

| Test | Orphan path | NPE trigger | External intervention |
|---|---|---|---|
| `testNoLoopInsertThenExternalUpdate` | no-loop | UPDATE (doLeftTupleUpdate) | `ksession.update()` |
| `testNoLoopCrossRuleModify` | no-loop | UPDATE (doLeftTupleUpdate) | none — R2's `modify` |
| `testLockOnActiveInsertThenExternalUpdate` | lock-on-active | UPDATE (doLeftTupleUpdate) | `ksession.update()` |
| `testNoLoopInsertRetractNoExternalUpdate` | no-loop | DELETE (doLeftDelete) | none — R2's `retract` |

The Obscurate.drl reproducer is in `DroolsTest.java` (Ex-basic-drl-10.2-obscurated project):

| Test | Trigger | External intervention |
|---|---|---|
| `testRemoveDormantTupleNPE` | UPDATE via external update on GUEST | `ksession.update()` |
| `testRemoveDormantTupleNPE_noExternalUpdate` | DELETE via R2's retract of trimmed container | none |

## Fix approaches

### A. Explicit `MatchState` field (recommended)

Add an explicit state field to `RuleTerminalNodeLeftTuple` that tracks which list the tuple belongs to:

```java
enum MatchState { NONE, ACTIVE, DORMANT, REMOVED }
private MatchState matchState = MatchState.NONE;
```

**Four states:**

- **NONE** — tuple created at the join node but not yet added to any RuleExecutor list (initial state, or blocked by no-loop / lock-on-active). Still linked at the join node and can receive future propagations.
- **ACTIVE** — tuple is in `activeMatches`, queued for firing.
- **DORMANT** — tuple is in `dormantMatches` (fired, parked for serialization, or otherwise tracked but not active).
- **REMOVED** — tuple was explicitly deleted via `doLeftDelete`. The join node has unlinked it. No further propagations should reach it. Terminal state.

**State transitions:**

```
NONE ──→ ACTIVE   (addActiveTuple / doLeftTupleInsert normal path)
NONE ──→ DORMANT  (addDormantTuple / activationsFilter path)
NONE ──→ REMOVED  (doLeftDelete on orphan — no list to remove from)
ACTIVE ──→ DORMANT (getNextTuple: fired / removeActiveTuple: stagedType != DELETE)
ACTIVE ──→ REMOVED (removeActiveTuple: stagedType == DELETE, then doLeftDelete)
DORMANT ──→ ACTIVE  (modifyActiveTuple)
DORMANT ──→ REMOVED (removeDormantTuple from doLeftDelete)
```

**Usage in `RuleExecutor`:**

```java
public void modifyActiveTuple(RuleTerminalNodeLeftTuple tuple) {
    if (tuple.getMatchState() == MatchState.DORMANT) {
        removeDormantTuple(tuple);
    }
    // NONE → ACTIVE is also valid (orphan receiving its first UPDATE)
    addActiveTuple(tuple);
}
```

**Usage in `doLeftDelete`:**

```java
if (leftTuple.getMatchState() == MatchState.ACTIVE) {
    executor.removeActiveTuple(leftTuple);
} else if (leftTuple.getMatchState() == MatchState.DORMANT) {
    executor.removeDormantTuple(leftTuple);
}
// NONE → nothing to remove from any list, just mark REMOVED
// REMOVED → double delete, should not happen (log warning)
leftTuple.setMatchState(MatchState.REMOVED);
```

**Why NONE vs REMOVED matters:**

- **NONE** (never added): Tuple is alive at the join node. A subsequent UPDATE from a different rule should be handled — the tuple transitions to ACTIVE (fresh activation).
- **REMOVED** (explicitly deleted): Tuple is dead. The join node has unlinked it. Any subsequent propagation reaching this tuple is a bug in the join node cleanup — can be logged as a warning rather than silently accepted or crashed on.

**Pros:**
- Makes the state machine explicit and enforceable. Eliminates the DORMANT/ORPHAN ambiguity.
- Single authoritative source of truth, replacing three indirect signals (`memory`, `isQueued`, `previous`).
- Fixes both the no-loop/lock-on-active path AND the TMS path with the same mechanism.
- REMOVED state serves as a safety net for catching join-node unlinking bugs.
- Can add assertions at each transition during development.

**Cons:**
- Adds one field to every terminal tuple (minor memory cost — one enum reference).
- Requires updating all state transition points — risk of missing one.

### B. Fix the orphan creation — unlink at join node

When `doLeftTupleInsert` returns early (no-loop / lock-on-active), also unlink the child from the join node:

```java
if (rtnNode.getRule().isNoLoop() && sameRules(rtnNode, pctx.getTerminalNodeOrigin())) {
    leftTuple.unlinkFromLeftParent();
    leftTuple.unlinkFromRightParent();
    return;
}
```

**Pros:** Prevents the orphan from existing at all.

**Cons:** When a different rule later modifies a fact, the no-loop condition no longer applies. The unlinked tuple is gone — the join node won't re-create it, potentially missing a valid rule activation. This may break rule semantics.

### C. Park blocked tuples in dormant

When `doLeftTupleInsert` blocks a tuple, add it to `dormantMatches`:

```java
if (rtnNode.getRule().isNoLoop() && sameRules(rtnNode, pctx.getTerminalNodeOrigin())) {
    executor.addDormantTuple(leftTuple);
    return;
}
```

**Pros:** Simple. Tuple is always in a known list. Consistent with the existing `activationsFilter` path which already parks never-fired tuples in dormant (lines 136 and 215).

**Cons:** `modifyActiveTuple` and `doLeftDelete` would find the tuple in dormant and handle it correctly, but the tuple was never fired. If any code inspects dormant matches and assumes all entries were fired, this could cause subtle issues.

### D. Make `modifyActiveTuple` / `doLeftDelete` tolerant (PR #6707 approach)

Check before removing:

```java
public void modifyActiveTuple(RuleTerminalNodeLeftTuple tuple) {
    if (tuple.getPrevious() != null || dormantMatches.getFirst() == tuple) {
        removeDormantTuple(tuple);
    }
    addActiveTuple(tuple);
}
```

**Pros:** Minimal change. Fixes both paths.

**Cons:** Hides the state problem. Silently accepts orphans. If a tuple genuinely should be in dormant but was incorrectly removed, this masks the real bug. Does not address the underlying design issue.

### Recommendation

**Approach A (`MatchState` field)** is the most systematic fix. It directly addresses the root cause — the tuple's list membership becomes explicit rather than inferred. It fixes all known trigger paths (UPDATE via `modifyActiveTuple`, DELETE via `doLeftDelete`, and the TMS `stageLeftTuple` path) with a single mechanism.

**Approach C (park in dormant)** is the simplest pragmatic fix for the no-loop/lock-on-active path specifically, with existing precedent in the codebase. It could be combined with Approach A for defense in depth.

**Approach D** is the minimum viable fix but does not address the design concern about implicit state.

---

# Other Possible NPE Paths in removeDormantTuple

Approach C (park no-loop/lock-on-active blocked tuples in dormantMatches) fixes the primary orphan-creation paths in `doLeftTupleInsert`. This document analyzes other code paths where a tuple could end up outside both `activeMatches` and `dormantMatches`, making it vulnerable to NPE in `removeDormantTuple` (or `LinkedList.remove()`).

## 1. TMS `cancelActivation` Path — VULNERABLE

### Orphan creation

`removeActiveTuple` intentionally skips `addDormantTuple` when `stagedType == DELETE`:

```java
// RuleExecutor.removeActiveTuple
public void removeActiveTuple(RuleTerminalNodeLeftTuple tuple) {
    tuple.setQueued(false);
    activeMatches.remove(tuple);
    if (tuple.getStagedType() != Tuple.DELETE) {
        addDormantTuple(tuple);
    } // if Tuple.DELETE, the tuple should be removed entirely
    ...
}
```

This is correct by itself — a DELETE-staged tuple should leave both lists. The problem arises when TMS side effects cause a different tuple to hit this path prematurely.

### Scenario

1. Tuples A and B are both in `dormantMatches` for the same rule. A blocks B via `blockMatch()`.
2. A fact change stages both A and B as DELETE.
3. `doLeftDeletes` processes A first:
   - `A.cancelActivation()` → `removeAllBlockersAndBlocked(A)` → B is unblocked
   - `stageLeftTuple(B)` → `modifyActiveTuple(B)`: removes B from dormant, adds B to active
   - A is removed from dormant via `removeDormantTuple(A)` — success
4. `doLeftDeletes` processes B:
   - `B.getMemory() != null` (B is in active from step 3) → `removeActiveTuple(B)`
   - `stagedType == DELETE` → B is NOT added to dormant → **B is orphan**
5. A subsequent UPDATE on B → `modifyActiveTuple(B)` → `removeDormantTuple(B)` → **NPE**

### Applicability

Requires `blockMatch()`, which is part of the declarative agenda — an **experimental feature**, off by default (`DeclarativeAgendaOption.DISABLED`), that must be explicitly enabled. The API javadoc warns it "may change or disable at any time." Without declarative agenda enabled, `blockMatch()` is unavailable, the `blocked`/`blockers` fields remain null, and `removeAllBlockersAndBlocked` is a complete no-op. This is a very narrow scenario.

### Status

**Not fixed by Approach C.** Would require Approach A (`MatchState` enum) or Approach D (guard in `removeDormantTuple`).

## 2. `RuleTerminalNode.cancelMatch` — SAFE (orphan, but no subsequent NPE trigger)

### What it does

Called from `kcontext.cancelMatch()` in rule consequences (declarative agenda feature). Calls `doLeftDelete` directly, bypassing upstream beta node processing:

```java
// RuleTerminalNode.cancelMatch
public void cancelMatch(InternalMatch match) {
    if ( match.isQueued() ) {
        TupleImpl leftTuple = match.getTuple();
        if ( match.getRuleAgendaItem() != null ) {
            if ( leftTuple.getMemory() != null ) {
                leftTuple.getMemory().remove( leftTuple );
            }
        }
        RuleExecutor ruleExecutor = ...;
        PhreakRuleTerminalNode.doLeftDelete(..., ruleExecutor, leftTuple);
    }
}
```

The `isQueued()` guard means `cancelMatch` only operates on tuples in `activeMatches`. After `memory.remove(leftTuple)` clears the memory pointer, `doLeftDelete` finds `getMemory() == null` and `stagedType != DELETE` (the tuple was not staged via the network), so neither branch in `doLeftDelete` executes a list removal. The tuple ends up in neither list.

### Why it's safe

The tuple stays linked to its parent at the join node level (no `unlinkAndDeleteChildLeftTuple`), but `isQueued` remains `true` — it was never set to `false` because `removeActiveTuple` was never called. When a subsequent UPDATE reaches the tuple via the join node, `doLeftTupleUpdate` checks `!leftTuple.isQueued()` (line 229) — this is `false`, so `modifyActiveTuple` is never called. The update is silently ignored.

### Note

`cancelMatch` is NOT used by activation group clearing. `clearAndCancelActivationGroup` uses `internalMatch.remove()` → `dequeue()` → `removeActiveTuple()`, which moves the tuple to dormant (since `stagedType != DELETE`). That path is fully safe.

## 3. Accumulate Result Tuple Reuse — SAFE

### Non-standard lifecycle

The accumulate node retains its result tuple in `AccumulateContextEntry.resultLeftTuple` and reuses the same instance across insert/delete/re-insert cycles. The result tuple is created with the `TupleImpl(InternalFactHandle, TupleImpl, Sink)` constructor, which sets `leftParent` but does NOT add the tuple to the parent's child chain (no `setFirstChild`/`setLastChild`/`handleNext` linking). The tuple is invisible to `getFirstChild()` iteration — only the accumulate node holds a reference.

The lifecycle is controlled by the `isPropagated` flag, not by link/unlink:

```java
if ( accPropCtx.isPropagated()) {
    if (isAllowed) {
        trgLeftTuples.addUpdate(childLeftTuple);    // UPDATE
    } else {
        trgLeftTuples.addDelete(childLeftTuple);    // DELETE
        accPropCtx.setPropagated( false );
    }
} else if (isAllowed) {
    trgLeftTuples.addInsert(childLeftTuple);         // INSERT
    accPropCtx.setPropagated( true );
}
```

### After DELETE, the tuple is temporarily in neither list

When the terminal node processes the accumulate's DELETE, the tuple is removed from `activeMatches` or `dormantMatches`. It is temporarily in neither list.

### Why it's safe

The `isPropagated` flag prevents any path from calling `removeDormantTuple` on the orphaned tuple:

1. **No double-DELETE**: After DELETE, `isPropagated` is `false`. The accumulate can only stage INSERT next — never UPDATE or DELETE. `doLeftTupleInsert` calls `addActiveTuple` (or `addDormantTuple` if blocked), never `removeDormantTuple`.

2. **No external triggers**: The result tuple is not in any parent's child chain. No other node can discover it via `getFirstChild()` iteration, so no external UPDATE or DELETE propagation can reach it.

3. **Left parent deletion is guarded**: `propagateDelete()` checks `isPropagated()` before staging DELETE, preventing DELETE on a tuple that's already been removed.

## 4. `PhreakBranchNode` Direct `doLeftDelete` — SAFE (leaked in dormant, no NPE)

### What it does

The branch node (`ConditionalBranchNode`) has two potential child tuples per parent: `rtnLeftTuple` (the conditional consequence branch) and `mainLeftTuple` (the default continuation). The helper class `BranchTuples` finds these by walking `leftTuple.getFirstChild()` and checking each child's sink.

For the rtn branch, the branch node calls `removeActiveTuple` and `doLeftDelete` directly — no `unlinkAndDeleteChildLeftTuple`, no network-level DELETE staging. For the main branch, it uses the standard `deleteChildLeftTuple` pattern.

### Delete path (lines 207-211)

```java
if (branchTuples.rtnLeftTuple != null) {
    if ( branchTuples.rtnLeftTuple.getMemory() != null ) {
        executor.removeActiveTuple(branchTuples.rtnLeftTuple);
    }
    PhreakRuleTerminalNode.doLeftDelete(activationsManager, executor, branchTuples.rtnLeftTuple);
}
```

The same pattern appears in the update path (lines 145-148, 156-159) when the branch condition changes and the old rtn child must be deleted.

### Why it's safe

**Tuple in active** (`getMemory() != null`):
1. `removeActiveTuple` → `stagedType != DELETE` (not staged by the network) → `addDormantTuple` → tuple moves to dormant
2. `doLeftDelete` → `getMemory() == null`, `stagedType != DELETE` → neither branch fires
3. Result: tuple leaks in dormant, but no `removeDormantTuple` call → no NPE

**Tuple in dormant** (`getMemory() == null`):
1. `removeActiveTuple` is skipped
2. `doLeftDelete` → `getMemory() == null`, `stagedType != DELETE` → neither branch fires
3. Result: tuple stays in dormant, no `removeDormantTuple` call → no NPE

The rtn branch tuple is never staged as `Tuple.DELETE` by the network — it is found directly via `getBranchTuples`. Since `doLeftDelete`'s else-if requires `stagedType == DELETE`, the `removeDormantTuple` call is never reached. The child is also not unlinked from its parent, but this doesn't create an NPE risk.

### Note

The tuple leaked in dormant is a minor issue (it stays until the session is disposed), but not an NPE risk and not in scope for the `removeDormantTuple` fix.

## Summary

| Path | Orphan created? | NPE possible? | Fixed by Approach C? |
|------|----------------|---------------|---------------------|
| `doLeftTupleInsert` no-loop early return | Yes | Yes | **Yes** |
| `doLeftTupleInsert` lock-on-active early return | Yes | Yes | **Yes** |
| TMS `cancelActivation` side effects | Yes | Yes | **No** |
| `cancelMatch` (declarative agenda) | Yes | No (`isQueued` guard) | N/A |
| Accumulate result tuple reuse | Yes (temporary) | No (`isPropagated` guard) | N/A |
| `PhreakBranchNode` direct `doLeftDelete` | No (leaked in dormant) | No (`stagedType != DELETE` guard) | N/A |
| Activation group clearing | No (goes to dormant) | No | N/A |
