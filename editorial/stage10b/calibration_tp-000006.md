# Stage 10B Calibration Proposal — `TP-000006`

**Topic:** Loop Invariant、数学归纳法、算法正确性证明  
**Editorial title:** Loop Invariants, Mathematical Induction, and Correctness Proofs  
**Status:** Separate editorial proposal. Not integrated into `dsa_roadmap.html`.  
**Identity preserved:** `TP-000006`, module `M00`, curriculum order 3 / 50.  
**Canonical example / Lab cases / visualizer:** none in the source; none added here.

## Why this Topic

I selected `TP-000006` because it is foundational and structurally different from the four pilot articles.

- It is early in the curriculum (order 3) and supplies the correctness vocabulary used later by binary search, greedy algorithms, and recursion.
- It is not one of the four training examples, so it tests whether the playbook can be applied without copying a revised draft.
- Its original scope is stable: loop invariants, mathematical induction, and correctness proofs. There are no canonical example or visualizer contracts to preserve.
- Its current weakness is conceptual rather than cosmetic: it states the three proof obligations but never proves a complete loop, never explicitly connects the obligations to induction, and uses `lower_bound` before that Topic is taught.

## Learning objective and prerequisites

**Objective:** After reading, the learner can state a loop invariant, prove initiation, maintenance, termination/progress, and exit implication for a simple loop, and explain why the logical part of the proof is mathematical induction.

**Prerequisites:** Basic Python variables, lists, loops, functions, and the idea of a precondition. Mathematical induction is introduced here; it is not assumed as prior knowledge.

## Diagnosis of the current article

1. The invariant is introduced as a “contract,” which is the right frame, but the article never shows a complete proof for a concrete loop.
2. The three obligations are listed, but they remain labels. The learner sees what to prove, not how a proof reads.
3. Induction appears only in the final paragraph. The mapping between initiation/maintenance and base case/inductive step is asserted, not demonstrated.
4. The `lower_bound` example is a forward dependency: `TP-000055` is taught much later. A learner at order 3 should not need a later Topic to understand this one.
5. Termination is mentioned but not proved with a decreasing measure. “The loop must eventually stop” is a claim, not an argument.
6. The failure modes are named but not diagnosed against a concrete broken invariant.
7. The article does not distinguish partial correctness from total correctness.
8. There is no code, so the invariant is not tied to actual update branches.

## Proposed structure

1. A loop that can fail silently: a buggy maximum function.
2. The invariant as a contract: precondition, postcondition, invariant.
3. A complete proof for `find_max`.
4. Induction as the same proof schema.
5. A while-loop example with early exit and a termination variant.
6. A reusable proof template.
7. Where proofs break.
8. What correctness does not prove.

The structure keeps the original Topic identity and scope. It replaces the forward-referenced `lower_bound` example with two self-contained loops.

---

# Loop Invariants, Mathematical Induction, and Correctness Proofs

## 1. A loop that can fail silently

Consider a function that returns the largest value in a list:

```python
def find_max_buggy(nums):
    best = 0
    for x in nums:
        if x > best:
            best = x
    return best
```

For `[3, 1, 4, 1, 5]`, it returns `5`. For `[-5, -2, -9]`, it returns `0`, which is not in the list.

The loop did not crash. It produced a wrong answer because the initial value `0` silently assumed that the maximum was at least zero. A test on one positive list would not reveal the defect.

The question we need is not “does this loop look right?” It is:

> What sentence about `best` and the part of the list already processed is true before every iteration?

That sentence is a **loop invariant**.

The corrected version makes the assumption explicit:

```python
def find_max(nums):
    if not nums:
        raise ValueError("find_max requires a non-empty list")

    best = nums[0]
    for i in range(1, len(nums)):
        if nums[i] > best:
            best = nums[i]
    return best
```

The guard clause is part of the contract: this article proves correctness for non-empty lists. What the function should do for an empty list is a separate design decision.

## 2. The invariant is a contract, not a running commentary

A loop invariant is a property of the program state that holds:

- before the first iteration;
- after every iteration, before the next test;
- when the loop exits.

It is not a description of every assignment. It is the sentence that explains why the loop cannot silently lose the answer.

For a loop, write down three things before proving anything:

| Component | Question it answers |
|---|---|
| Precondition | What must be true before the loop starts? |
| Invariant | What remains true throughout the loop? |
| Postcondition | What must be true when the loop ends? |

For `find_max`, with `n = len(nums)` and `nums` non-empty:

- **Precondition:** `n >= 1`.
- **Postcondition:** `best == max(nums[0:n])`.
- **Invariant:** at the start of iteration `i`, `best == max(nums[0:i])`.

The invariant uses a prefix, not the whole list. That is deliberate. Before the loop finishes, the whole list has not been processed, so claiming `best == max(nums)` would be false. A useful invariant must be true at the point where it is asserted and strong enough to imply the postcondition at exit.

The proof has four obligations:

1. **Initiation:** the invariant holds before the first iteration.
2. **Maintenance:** if it holds at the start of an iteration, one iteration preserves it.
3. **Termination/progress:** a decreasing measure or finite iterator proves that the loop reaches its exit.
4. **Exit implication:** when the loop ends, the invariant plus the exit condition implies the postcondition.

Initiation, maintenance, and exit implication establish **partial correctness**: if the loop reaches its exit, the result satisfies the postcondition. Termination/progress establishes that the loop actually reaches its exit. Partial correctness plus termination gives **total correctness**. Initiation and maintenance alone do not establish partial correctness, because they do not connect the invariant to the postcondition. Termination/progress and exit implication alone do not establish total correctness, because they do not establish the invariant at entry or its preservation.

Mathematical induction proves a predicate for every finite `k` in its range. It does not by itself prove that program execution reaches the exit. The induction argument and the progress argument therefore answer different questions.

## 3. A complete proof for `find_max`

Use the corrected code:

```python
def find_max(nums):
    if not nums:
        raise ValueError("find_max requires a non-empty list")

    best = nums[0]
    for i in range(1, len(nums)):
        if nums[i] > best:
            best = nums[i]
    return best
```

Let `n = len(nums)` and assume `n >= 1`.

**Invariant `I(i)`:** at the start of iteration `i`, `best == max(nums[0:i])`, where `1 <= i <= n`.

### Initiation

Before the first iteration, `i = 1` and `best = nums[0]`. The prefix `nums[0:1]` contains exactly `nums[0]`, so:

\[
best = \max(nums[0:1])
\]

The invariant holds.

### Maintenance

Assume `I(i)` holds at the start of iteration `i`, with `1 <= i < n`. The body compares `nums[i]` with `best`.

- If `nums[i] > best`, the code sets `best = nums[i]`. The new value is the larger of the old `best` and `nums[i]`, so it is `max(nums[0:i+1])`.
- If `nums[i] <= best`, `best` is unchanged. The maximum of the old prefix and `nums[i]` is still the old `best`, so it is again `max(nums[0:i+1])`.

Either branch establishes:

\[
best = \max(nums[0:i+1])
\]

The for-loop then advances `i` to `i + 1`, which is exactly the invariant for the next iteration.

### Termination/progress

`range(1, n)` is finite and `i` increases by one each iteration. The measure `n - i` decreases by one and is bounded below by zero, so the loop reaches its exit. For a `for` loop over a finite range this progress is immediate; for a `while` loop it must be proved. This argument establishes only that the loop exits. It does not by itself prove that `best` is the maximum; that is the exit implication.

### Exit implication

When the loop ends, `i = n`. By the invariant:

\[
best = \max(nums[0:n]) = \max(nums)
\]

which is the postcondition.

Combined with termination/progress, this establishes total correctness. The termination argument proves only that the loop exits; it does not prove the returned value.

For `n = 1`, the loop body never runs. At `i = 1 = n`, `best = nums[0] = max(nums[0:1])`, so the same argument still applies.

### Complexity

The loop performs one comparison per element after the first, so the running time is `Theta(n)`. It stores `best`, `i`, and a few temporaries, so auxiliary space is `Theta(1)`, excluding the input list. The proof of correctness does not by itself establish these bounds; they are separate claims about the implementation.

## 4. Induction is the logical schema; progress is separate

The `find_max` proof is mathematical induction over the number of processed elements.

Define `P(k)` for `1 <= k <= n`:

\[
P(k): \text{ after processing the first } k \text{ elements, } best = \max(nums[0:k]).
\]

- **Base case:** `P(1)` holds because `best = nums[0]`.
- **Inductive step:** assume `P(k)`; processing `nums[k]` establishes `P(k+1)` by the same case split as the maintenance proof.
- **Conclusion:** `P(n)` holds, so `best = max(nums[0:n])`.

The loop-invariant version and the induction version are the same argument with different vocabulary:

| Loop invariant | Induction |
|---|---|
| Initiation | Base case |
| Maintenance | Inductive step |
| Exit implication (invariant + exit condition) | Conclusion at `n` |
| Termination/progress | Not supplied by induction; prove separately |

In obligation terms, initiation, maintenance, and exit implication establish partial correctness. Termination/progress is the separate termination premise; partial correctness plus termination gives total correctness.

This is why a loop invariant is often described as “induction over the iterations.” The description is accurate for the logical chain from base case to conclusion, but it is incomplete as a correctness proof: induction establishes `P(n)` for every finite `n` in range, not that the program actually reaches `n`. Progress/termination remains an operational obligation.

## 5. A while-loop example with early exit

Not every loop is a `for` loop over a fixed range. Consider finding the first occurrence of a target:

```python
def first_occurrence(nums, target):
    i = 0
    while i < len(nums) and nums[i] != target:
        i += 1
    return i if i < len(nums) else -1
```

**Postcondition:** return the smallest index `i` such that `nums[i] == target`, or `-1` if no such index exists.

**Invariant:** before each evaluation of the loop condition, `target` does not occur in `nums[0:i]`.

### Initiation

`i = 0`, so the prefix is empty. The target cannot occur in it. The invariant holds.

### Maintenance

Suppose the invariant holds and the loop condition is true. Then `i < len(nums)` and `nums[i] != target`. The prefix `nums[0:i]` contains no target, and the current element is not the target, so `nums[0:i+1]` contains no target. After `i += 1`, the invariant holds for the new index.

### Termination/progress

`i` increases by one each iteration and is bounded above by `len(nums)`, so the loop terminates. This argument establishes only that the loop exits; it does not by itself prove which value is returned.

### Exit implication

There are two possible exits:

1. **Target found.** If the loop stops because `nums[i] == target`, the invariant says no earlier index contains the target; the function returns `i`, the first occurrence.
2. **Search exhausted.** If the loop stops because `i == len(nums)`, the invariant says no target occurs in `nums[0:n]`; the function returns `-1`.

### Trace

For `nums = [4, 7, 7, 9]` and `target = 7`:

| Check | `i` | Prefix `nums[0:i]` | Condition |
|---|---:|---|---|
| before iteration | 0 | `[]` | `0 < 4` and `4 != 7`: enter |
| after first step | 1 | `[4]` | `1 < 4` and `7 != 7`: exit |

The function returns `1`, the first occurrence. For `target = 5`, `i` reaches `4`, the prefix is the whole list with no `5`, and the function returns `-1`.

### Test cases

| Case | `nums` | `target` | Expected | Observed |
|---|---|---|---:|---:|
| Empty list | `[]` | `5` | `-1` | `-1` |
| First-position match | `[7, 7, 9]` | `7` | `0` | `0` |
| Duplicate match | `[4, 7, 7, 9]` | `7` | `1` | `1` |
| Missing target | `[4, 7, 7, 9]` | `5` | `-1` | `-1` |
| Last-position match | `[4, 9, 8, 7]` | `7` | `3` | `3` |

All five cases were executed against the implementation above; the command and full output are recorded in `verification_evidence.md`.

This example shows that the invariant must match the actual exit conditions. A generic statement such as “the answer is somewhere ahead” would not distinguish the found case from the exhausted case.

## 6. A reusable proof template

For a loop with precondition `P`, invariant `I`, and postcondition `Q`:

1. **State the invariant in terms of the variables that change.** Use a prefix, a range, a frontier, or a processed set.
2. **Prove initiation.** Show that the initialization establishes `I` before the first test.
3. **Prove maintenance.** At the top of an arbitrary iteration, assume `I` and the guard. Show that every branch re-establishes `I` after the body.
4. **Prove termination/progress.** Identify a measure that strictly decreases and is bounded below, or a finite iterator that advances.
5. **Prove exit implication.** Use `I` and the negation of the guard to imply `Q`.
6. **Check the degenerate case.** Does the loop body run zero times? The invariant must still imply the postcondition.

Steps 2, 3, and 5 establish partial correctness. Step 4 establishes termination. Partial correctness plus termination gives total correctness. Do not present steps 2 and 3 alone as a partial-correctness proof, and do not present steps 4 and 5 alone as a total-correctness proof.

A compact way to write the proof is:

> Initialization establishes `I`. If `I` holds and the guard is true, each branch preserves `I`; therefore `I` holds before every iteration. The variant decreases, so the loop terminates. At exit, `I` and the negated guard imply `Q`.

That paragraph is only a summary. The actual proof must still name the invariant and show the branch calculations. Induction over the iteration count proves the logical chain; it does not replace the separate progress argument.

## 7. Where correctness arguments break

### Too weak

Invariant: “`best` is some element of the list.”

This is true, but it does not imply that `best` is the maximum. A weak invariant can survive every iteration and still fail the postcondition.

### Too strong

Invariant: “`best` is the maximum of the whole list” before the loop has processed the whole list.

This is false at initiation for most inputs. A false invariant cannot be maintained.

### No progress

Invariant: “`i` is a valid index.”

A loop that never changes `i` can preserve this forever. The invariant is true, but the algorithm does not terminate. Termination/progress is a separate obligation.

### Off-by-one language

“The prefix through `i` has been processed” versus “the prefix before `i` has been processed” changes both the invariant and the update. Mixing inclusive and half-open ranges is a common source of proofs that look right but describe a different program.

### Proving a different program

If the invariant says `best` is the maximum of the prefix, but the code updates `best` only when `nums[i] > best` and then also overwrites it on equality, the proof must match the actual branch. A proof of an imagined implementation is not a proof of the submitted code.

### Examples as proof

Testing `[3, 1, 4]`, `[-5, -2, -9]`, and `[2, 2, 2]` is useful for finding defects. It does not establish correctness for every non-empty list. The invariant argument does.

## 8. What correctness does not prove

A correctness proof is relative to a precondition and postcondition. It does not prove:

- that the precondition is appropriate for every caller;
- that the function handles invalid input gracefully;
- that the running time or memory usage is acceptable;
- that the Python implementation cannot raise an unexpected exception;
- that concurrent or mutable shared state is safe.

For `find_max`, the proof assumes a non-empty list. If the application wants a total function over all lists, the empty case needs its own contract and proof. “Correct for non-empty lists” and “correct for every list” are different claims.

The proof also uses a unit-cost model for comparisons and assignments. Python’s arbitrary-precision integers are not constant-time in bit complexity, but that is outside the model used here. State the model when it matters.

## 9. What this article deliberately does not do

- It does not introduce Hoare logic or a full formal program logic. The proof is rigorous but informal.
- It does not use `lower_bound`, avoiding a forward dependency on `TP-000055`.
- It does not add a canonical example or Lab cases; the source Topic has none, and adding one would change the integration contract.
- It does not claim that every algorithm needs a loop invariant. The technique is most useful when a loop maintains a state that must be explained.

## Technical claims and uncertainty

**Claims I could verify confidently**

- The `find_max` invariant and proof are standard and internally consistent for non-empty lists.
- The `first_occurrence` invariant correctly handles found and exhausted cases.
- Initiation, maintenance, termination/progress, and exit implication are the standard obligations for partial and total correctness; induction alone does not prove termination.
- The induction mapping is the standard relationship between loop invariants and induction over iterations.
- `Theta(n)` time and `Theta(1)` auxiliary space for `find_max` under the unit-cost model.

**Claims I could not confidently verify from the source**

- Whether the curriculum expects formal Hoare triples at this stage. I assumed informal but rigorous invariant reasoning.
- Whether `ValueError` is the preferred application convention for an empty input. The proof only needs an explicit precondition; the exception choice is editorial.
- Whether `find_max` is the best example for this Topic or whether the curriculum has an intended example elsewhere. It is a new editorial example, not a canonical app example.
- Whether the application's Python runtime or Lab engine imposes any additional behavior on empty inputs. No app contract was inspected for this proposal.
- Whether the Topic should mention strong induction or only simple induction. The `find_max` proof needs only simple induction; more complex loops may need strong induction, which is noted but not developed.

**Integration statement:** This is a standalone editorial proposal. No application file, canonical example, Lab case, visualizer, curriculum entry, or published bundle was modified.
