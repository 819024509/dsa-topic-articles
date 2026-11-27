# Editorial Playbook — DSA Topic Articles

**Status:** Working standard, first calibration pass  
**Scope:** Reusable rules for authoring and revising Topic Articles in the local DSA learning application.  
**Authority:** This document governs editorial work. It does not authorize changes to `dsa_roadmap.html`, the published bundle, curriculum identity, canonical examples, Lab cases, visualizers, or storage.

## 0. Purpose

The article should make a capable learner understand **why an algorithm or concept behaves as it does**, not merely recognize its name, formula, or final answer.

A useful test is not “does the prose sound polished?” It is:

> After reading, can the learner reconstruct the mechanism, state the assumptions, work a small example, and explain why the code is correct or where it fails?

The pilot revisions were most successful when they replaced abstract claims with a concrete trace, made a contract explicit, or separated two ideas that are easy to confuse. They were least successful when they added fluent prose without adding a new mental model.

## 1. Principles extracted from the four pilot articles

These principles are not independent writing tips. Each addresses a specific failure mode seen in the originals or revisions.

### 1.1 Teach a mechanism before naming it

**Principle:** Begin with a concrete operation, trace, or code fragment; then name the abstraction.

**Why:** A definition such as “Big-O is an asymptotic upper bound” is compact but empty until the learner has seen a cost grow with input size. The revised `TP-000001` draft improves the original by showing `find_max` before the notation table. The learner can see that the loop performs one comparison per element, then attach the word “linear” to that observation.

**What it prevents:** Definitions that can be memorized but not applied; prose that sounds explanatory while leaving the causal mechanism invisible.

**Caveat:** The concrete example must be small enough to hold in working memory and must expose the concept, not merely be thematically related.

### 1.2 Make the contract explicit

**Principle:** For algorithms and data structures, state the precondition, postcondition, invariant, and termination argument when correctness is part of the learning objective.

**Why:** The original `TP-000055` article is strong because it treats binary search as range maintenance, not as “pick a midpoint.” The revised draft extends that strength to both lower and upper bound. Once the invariant is explicit, the update rule (`hi = mid` versus `hi = mid - 1`) stops being an arbitrary coding convention and becomes a consequence of the contract.

**What it prevents:** Explanations that teach a trace but cannot explain why a boundary update is safe; code that passes examples but fails on duplicates or missing values.

### 1.3 Use contrast to teach a boundary

**Principle:** When two concepts are commonly confused, teach them together through a contrast table, a paired example, or a deliberately minimal code difference.

**Why:** The revised `TP-000055` draft separates three contracts: classic equality search, lower bound, and upper bound. The revised `TP-000114` draft separates DFS from BFS by frontier, exploration shape, and shortest-path guarantee. A contrast makes the discriminating feature visible. A definition alone often does not.

**What it prevents:** “Binary search” being treated as one algorithm with one return contract; “graph traversal” being treated as one procedure with cosmetic differences.

**Rule:** A contrast table must encode a real decision or consequence. If the rows do not change how the learner would choose or reason, the table is decoration.

### 1.4 Tie complexity to the actual representation and implementation

**Principle:** Complexity claims must name the input dimensions and the implementation assumptions that produce them.

**Why:** `O(V + E)` is true for adjacency-list traversal, not for every graph representation. `Theta(n)` for a loop assumes a constant-time loop body. `Theta(n log n)` for merge sort is a time bound; its auxiliary space is a separate claim. The revised drafts improve on generic complexity statements by naming adjacency lists, recursion depth, frontier size, and the difference between auxiliary and total space.

**What it prevents:** Complexity labels attached to an algorithm name rather than to the code being taught; conflating time, auxiliary space, call-stack depth, and total memory.

### 1.5 The title is a promise

**Principle:** Every term in the title must be taught at the promised depth, or the scope must be narrowed explicitly.

**Why:** The original `TP-000055` title promises upper bound but the article only implements lower bound. The original `TP-000114` title promises cycle detection but the body gives it one note. These are not prose problems; they are scope defects. The revised drafts repair both by giving upper bound and directed/undirected cycle detection real treatment.

**What it prevents:** A learner clicking a title for one concept and receiving another; an article that appears complete because the missing term is mentioned once.

### 1.6 A worked example should expose a decision point

**Principle:** Prefer an example that makes a boundary, failure, or invariant visible over an example that merely produces the right final answer.

**Why:** The duplicate example in `TP-000055` shows why lower and upper bound differ; an array of distinct values would hide the entire point. The BFS queue trace in `TP-000114` shows why vertices at distance 1 are discovered before distance 2; a final traversal order alone would not.

**What it prevents:** Examples used as decoration; traces that skip the intermediate state where the concept actually lives.

### 1.7 State assumptions before using a theorem or shortcut

**Principle:** A theorem is not a formula to apply; it is a conditional tool. State its conditions and show where the current problem meets them.

**Why:** The revised `TP-000004` draft is much clearer than the original because it builds the recursion tree before presenting the Master Theorem and explicitly lists uneven splits and subtract-and-conquer as outside the standard form. The remaining gap is that the standard assumptions (positive `f`, `a >= 1`, `b > 1`, base case, regularity) are still mostly implicit.

**What it prevents:** “Master Theorem says…” as a magic phrase; applying a correct theorem to a recurrence that does not have the required shape.

### 1.8 Examples do not replace proof, and proof does not replace examples

**Principle:** Use examples to build intuition and proof to establish generality. Do not let either substitute for the other.

**Why:** A learner can test `lower_bound` on five arrays and still miss the invariant failure caused by `hi = mid - 1`. Conversely, a proof with no trace is hard to internalize. The strongest articles alternate between a concrete state and the general claim that explains it.

**What it prevents:** “It works on my examples” correctness; formal-looking proofs disconnected from the code.

### 1.9 Do not overgeneralize for rhythm or emphasis

**Principle:** Avoid claims such as “these four observations cover most interview code” unless the article supplies the missing qualifications.

**Why:** Such sentences improve the prose rhythm but weaken trust. They are often false at the boundaries: sequential loops over different dimensions, nested loops with triangular bounds, hash tables with adversarial inputs.

**What it prevents:** Learners encoding a simplified rule that later fails; editorial prose that sounds authoritative without carrying evidence.

### 1.10 Preserve identity, scope, and integration contracts

**Principle:** A revision may improve sequence, examples, and explanation, but it must not silently change the Topic's record ID, curriculum position, canonical example contract, Lab cases, visualizer, or application architecture.

**Why:** The article is part of a larger learning system. A locally better article that changes a function name or case expectation breaks the lab; a “helpful” extra Topic changes the curriculum.

**What it prevents:** Editorial work becoming an uncoordinated application change.

## A. Instructional architecture

### A.1 Default sequence

Use this sequence unless the subject genuinely requires another shape:

1. **Concrete problem or operation.** Show a small input, a short code fragment, or a trace.
2. **Mechanism.** Explain what changes at each step and why.
3. **Name and define.** Introduce the formal term only after the learner has something to attach it to.
4. **Contract or invariant.** State what must remain true, or what the algorithm promises.
5. **General procedure or code.** Present the reusable algorithm in readable form.
6. **Worked example.** Trace meaningful intermediate states, including a boundary if one exists.
7. **Correctness reasoning.** Explain why the procedure satisfies its contract.
8. **Complexity.** Derive time and space from the actual implementation; separate them.
9. **Limits and variants.** State when the technique does not apply and what changes when it does.

This is a default, not a cage. A short concept article may combine steps 2–4; a data-structure article may put representation before operations; a proof article may put the contract first.

### A.2 How to introduce a concept

- Start with the learner's likely mental model, not with a historical aside.
- Use a minimal example that isolates the concept. Remove unrelated code.
- Ask a question the example makes unavoidable: “Which part of the range can still contain the answer?” “Why does every level of the recursion tree cost the same?”
- Delay the formal definition until the example has produced the need for it.
- After defining the term, return to the example and label the parts with the new vocabulary.

### A.3 How to decide section count

A section should correspond to a **new mental model**, a **new decision boundary**, or a **new proof obligation**. Do not create a section merely to hold a table or a paragraph.

- One section if the article is a single idea with one worked example.
- Several sections if the learner must distinguish multiple contracts (`lower` vs `upper`), multiple representations (adjacency list vs matrix), or multiple proof stages (initiation, maintenance, termination/progress, exit implication).
- If two sections cannot be summarized by different “after this section, the learner can…” statements, they probably belong together.

### A.4 Prerequisites and forward references

- Name the prerequisite concept and use it; do not assume the learner remembers a term from an earlier Topic without a short reminder.
- Avoid forward references when the referenced Topic appears later in the curriculum. `TP-000006` originally used `lower_bound`, which is taught in `TP-000055`; that is a sequencing defect even though the example is mathematically sound.
- If a forward reference is unavoidable, make the example self-contained enough that the learner does not need the later article to follow the proof.
- Preserve curriculum order; do not move a Topic merely to make an article easier to write.

### A.5 Article-type templates

**Concept / mathematical analysis article**
Problem → concrete quantity or trace → definition → theorem or rule → worked calculation → assumptions and limits → common misinterpretations.

**Data structure article**
ADT and operations → representation → invariant → operation traces → complexity table → tradeoffs → failure modes.

**Algorithm article**
Problem and input/output contract → invariant or greedy-exchange argument → pseudocode/code → trace → correctness → complexity → variants and non-applicability.

**Proof-oriented article**
Precondition/postcondition → proof obligations → one complete worked proof → induction or invariant schema → broken-proof examples → scope limits.

## B. Explanation quality

### B.1 Explain why, not only what

Every important claim should answer “because what mechanism?”

Weak: “Use `hi = mid` for lower bound.”
Stronger: “`mid` may be the first qualifying index, so discarding it would risk losing the answer; `hi = mid` keeps it in the uncertain range.”

Weak: “BFS finds shortest paths.”
Stronger: “The queue processes vertices in nondecreasing distance, and every edge adds exactly one step, so the first time a vertex is discovered is at its minimum edge count.”

### B.2 Use small examples to expose mechanism

- Keep the input small enough that the learner can track every state.
- Show the state that changes: `lo/hi/mid`, `best`, queue contents, visited set, recursion depth, DP table cell.
- Include at least one state where a naive rule would make the wrong choice.
- Do not show only the final output. The final output rarely explains the algorithm.

### B.3 Introduce terminology at the right time

- Use plain language first; attach the formal term immediately after the learner has seen the behavior.
- Define a term before using it in a proof.
- When two terms are close, define both and state the difference in one sentence.
- Avoid stacked jargon in an opening paragraph merely to sound rigorous.

### B.4 Invariants and correctness

When correctness matters, define:

- **Precondition:** what the input must satisfy.
- **Postcondition:** what the result promises.
- **Invariant:** what remains true before and after each iteration.

The proof has four obligations:

1. **Initiation:** why the invariant holds before the first iteration.
2. **Maintenance:** why one iteration preserves it.
3. **Termination/progress:** identify a decreasing measure or finite iterator and prove the loop reaches its exit. Progress establishes termination; it is not established by induction over the predicate alone.
4. **Exit implication:** why the invariant plus the negated loop condition implies the postcondition.

Initiation, maintenance, and exit implication establish **partial correctness**: if the loop reaches its exit, the postcondition holds. Termination/progress establishes that the loop actually reaches its exit. Partial correctness plus termination gives **total correctness**. Initiation and maintenance alone do not establish partial correctness, because they do not connect the invariant to the postcondition. Termination/progress and exit implication alone do not establish total correctness, because they do not establish the invariant at entry or its preservation. Mathematical induction proves a predicate for every finite `k` in its range, but it does not by itself prove that program execution reaches the exit. Keep the logical claim and the operational claim distinct.

If one obligation is omitted, say so explicitly rather than implying a complete proof.

### B.5 Avoid unexplained jumps

Common jumps to remove:

- “It is easy to see” when a boundary case is doing the work.
- “The complexity is O(n)” without naming the loop body or input dimension.
- “BFS is optimal” without “for unweighted graphs” or “for fewest edges.”
- “The Master Theorem gives…” without checking the recurrence shape.
- “The invariant is obvious” without initiation and maintenance.

## C. Mathematical and algorithmic accuracy

### C.1 Verify definitions and assumptions

Before drafting, write down:

- Input domain and size parameters (`n`, `V`, `E`, `r`, `c`).
- Whether the input can be empty, contain duplicates, be disconnected, be directed, be weighted, or contain negative values.
- Sortedness, nonnegative weights, simplicity of the graph, and other preconditions.
- The computational model: unit-cost operations, auxiliary space, recursion stack.

If the article cannot state an assumption, it should not make a claim that depends on it.

### C.2 Describe algorithm behavior precisely

- State loop bounds and interval conventions.
- Say what is marked, when it is marked, and what “visited” means.
- Distinguish “discovered,” “processed,” and “finished.”
- State the return contract, including sentinel values and insertion positions.
- Make code and prose agree on variable names and update rules.

### C.3 Distinguish similar but non-equivalent concepts

Recurring pairs:

- `O`, `Ω`, `Θ` vs best, average, worst case.
- Auxiliary space vs total space vs recursion depth.
- Lower bound vs upper bound vs classic equality search.
- DFS vs BFS; visited vs processed.
- Tree vs forest; connected component vs path.
- Undirected parent exception vs directed three-state cycle detection.
- Expected `O(1)` vs worst-case `O(1)`.
- Recursion tree intuition vs Master Theorem applicability.

When a pair is central to the Topic, give it a dedicated contrast, not a parenthetical mention.

### C.4 Complexity must reflect the implementation

- A loop contributes the cost of its body, not just its iteration count.
- Adjacency list and adjacency matrix change graph traversal cost.
- Hashing has expected and worst-case behavior.
- Recursion has call-stack space as well as heap allocations.
- Sorting may have `O(n log n)` time and `O(n)` auxiliary space; do not collapse them.
- State whether the bound is for the whole graph or only a reachable component.

### C.5 Proof discipline

- For loop invariants, state initiation, maintenance, termination/progress, and exit implication. Initiation, maintenance, and exit implication establish partial correctness; termination/progress establishes termination, and partial correctness plus termination gives total correctness.
- For mathematical induction, state the predicate, base case, inductive step, and conclusion. Do not claim that induction by itself proves program termination.
- For the Master Theorem, state the recurrence family, base case, and regularity condition where used.
- For greedy algorithms, state the exchange argument; “it seems optimal” is not a proof.
- For graph algorithms, state the graph class (simple/multigraph, directed/undirected) before using a parent or color rule.

### C.6 Numerical and boundary checks

- Test empty, singleton, all-equal, duplicate, missing-target, disconnected, and cycle cases where relevant.
- Check floor/ceiling effects in recurrences and binary-search midpoints.
- Recalculate a small instance by hand before publishing a table.
- If a bound is tight, say `Θ`; if only an upper bound is established, say `O`.

## D. Examples and Python implementations

### D.1 Choose examples that reveal behavior

Prefer:

- Duplicates for lower/upper bound.
- Empty and singleton inputs for boundary contracts.
- Disconnected vertices and isolated vertices for components.
- A cycle and a parallel edge for graph correctness.
- Negative values for a maximum/minimum initialization trap.
- Uneven splits for a recurrence outside the Master Theorem.

Avoid examples that vary only the data values while exercising the same path.

### D.2 Trace meaningful intermediate states

A trace should show the state variable that carries the invariant:

- `lo`, `hi`, `mid` and the surviving range.
- `best` and the processed prefix.
- Queue/stack contents and visited status.
- Recursion depth and returned value.
- DP cell dependencies.

Label why a branch was taken, not only what value resulted.

### D.3 Use readable, idiomatic Python

- Prefer clear names and direct control flow.
- Avoid one-liners that hide the invariant.
- Include a docstring or a one-line contract when the return value is non-obvious.
- State preconditions in code or prose, especially for empty inputs.
- Do not introduce classes, generics, or helper abstractions unless they reduce conceptual load.
- Keep code consistent with the canonical example if one exists; do not silently change the Lab function contract.
- Separate teaching code from the structured Lab-case JSON. The JSON is a technical contract, not the article's explanation.

### D.4 Edge cases belong where they teach

An edge case should appear because it exposes a boundary in the concept, not because a checklist demands one. For example:

- Empty list in `find_max` exposes the precondition.
- `target` below all values in lower/upper bound exposes insertion position 0.
- Isolated vertex in components exposes why scanning all vertices matters.
- Self-loop or parallel edge in cycle detection exposes why “visited neighbor” is not enough.

## E. Pedagogical depth

### E.1 Name common misconceptions and correct them

State the misconception, show why it is tempting, then give the discriminating example or invariant. For example:

- “Big-O means worst case” → separate the bound from the case.
- “Binary search is one algorithm” → separate equality, lower, and upper contracts.
- “DFS can find shortest paths” → show why depth-first order does not guarantee distance order.
- “Visited means processed” → show duplicate frontier entries when marking is delayed.
- “The Master Theorem always applies” → show an uneven split.

### E.2 State applicability and non-applicability

Every technique should answer:

- When is it valid?
- What assumption can break it?
- What is the next tool when the assumption fails?

For binary search: sorted under the same comparison. For BFS shortest paths: unweighted edges. For the Master Theorem: the standard recurrence shape and regularity condition. For a loop invariant: a loop that makes progress.

### E.3 Control cognitive load

- Introduce one new mental model at a time.
- Put advanced caveats after the core mechanism, not before it.
- Use tables for comparisons, not for paragraphs of prose.
- Keep paragraphs short enough that a learner can pause and reconstruct the state.
- Do not omit correctness reasoning merely to keep an article short; instead remove repetition and decorative examples.

## F. Writing style

- Use clear, natural instructional English.
- Prefer concrete verbs: “mark,” “discard,” “enqueue,” “compare,” “preserve.”
- Avoid generic openings and conclusions. Start with the problem; end with a limit or a reusable rule, not “In conclusion.”
- Define notation once and keep it stable.
- Use bold sparingly for the distinction the learner must retain.
- Avoid marketing language and false universals (“always,” “never,” “the best”) unless literally true.
- Do not repeat the summary in the final paragraph.
- Headings should state the learning move: “Why every level costs `n`” is better than “Recursion tree analysis.”

## G. Article-specific flexibility

The playbook is a standard for reasoning, not a single template.

| Article type | Put first | Essential middle | Required caution |
|---|---|---|---|
| Mathematical concept | Concrete quantity/trace | Definition, theorem, worked calculation | Assumptions and notation limits |
| Data structure | Operations and representation | Invariant, operation traces, complexity | Tradeoffs and degenerate cases |
| Algorithm | Problem contract and invariant | Code, trace, correctness, complexity | Variants and non-applicability |
| Proof-oriented | Pre/postcondition | One complete proof, induction schema | Broken proofs and scope |
| Graph algorithm | Representation and graph class | Frontier, discovery rule, correctness | Directed/undirected, weighted/unweighted |

Adapt by removing sections that do not carry a distinct learning move. Do not add a section merely because the template lists it.

## H. Revision workflow

1. Read the live source article, not only an old export.
2. State the Topic identity, title promise, prerequisites, and intended scope.
3. Diagnose weaknesses against the checklist.
4. Propose a structure before rewriting.
5. Draft the article as a separate editorial proposal.
6. Verify every code block, table, and complexity claim.
7. Mark technical claims that could not be verified from the source.
8. Submit for editorial review; do not integrate into the application without explicit approval.
9. When feedback arrives, extract the reusable principle and update this playbook only if the principle generalizes.

## Revision log

- **2026-11-27 — First calibration pass.** Created from the four pilot comparisons and the `TP-000006` calibration article. Added rules for title-as-contract, contrast teaching, explicit assumptions, and separation of proof from example.
- **2026-11-27 — Independent review corrections.** Standardized the four proof obligations as initiation, maintenance, termination/progress, and exit implication; corrected the exact merge-sort recurrence and the recursion-tree height wording; separated mathematical induction from program termination; added evidence requirements for the revised drafts, code execution, and repository integrity.
- **2026-11-27 — Final proof-standard consistency fix.** Corrected the logical relationship: initiation, maintenance, and exit implication establish partial correctness; termination/progress establishes termination; partial correctness plus termination gives total correctness. Rechecked the playbook, checklist, calibration article, and correction record for stale terminology.
