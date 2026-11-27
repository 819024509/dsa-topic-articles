# Stage 10B — Comparison Report for the Four Pilot Articles

**Inputs:** original articles read from the local exported repository (`dsa_roadmap.html` v4.24.0); revised drafts read in full from the Stage 10B attachment. The exact snapshot, source URL, SHA-256 revision identifier, and line ranges are recorded in `INPUT_EVIDENCE.md`.  
**Scope:** editorial analysis only. No application files, canonical examples, Lab cases, visualizers, or published output were modified.

## Summary

| Article | Main improvement in the revised draft | Main residual problem | Decision |
|---|---|---|---|
| `TP-000001` | Concrete `find_max` example before notation; growth-pattern table; clearer auxiliary-space discussion | Empty-input precondition missing; formal definitions still thin; some universal claims need qualification | Adopt structure, fix assumptions and definitions |
| `TP-000004` | Recursion-tree table makes `n log n` visible; Master Theorem cases applied to merge sort and binary search | Base case and standard theorem assumptions mostly implicit; “approximately `log n` levels” needs precision | Adopt with an assumptions box |
| `TP-000055` | Repairs the title/scope gap: lower bound, upper bound, shared invariant, duplicate example, classic search | No major technical error; a few boundary cases could be added | Adopt nearly as written |
| `TP-000114` | Repairs the cycle-detection gap; adds BFS distance trace, mark-on-discovery, directed three-state rule | BFS diagram is visually ambiguous; connected components should say “undirected”; memory table needs a width definition | Adopt with diagram and graph-class fixes |

The common pattern: every revision improves the **learning sequence**, but none is automatically correct merely because it is more fluent. The most valuable changes make an assumption, contract, or intermediate state visible. The weakest changes add polished prose without adding a new mental model.

---

## 1. `TP-000001` — Big-O / Big-Theta / Big-Omega

### 1.1 What was already good in the original

- The summary’s distinction — “a growth vocabulary, not a stopwatch” — is exactly the right frame. It prevents the common “Big-O predicts runtime” misconception before the notation table.
- The article explicitly separates asymptotic notation from best/average/worst-case analysis. That is a high-value distinction too often collapsed.
- The four traps are practical and non-decorative: constants, small inputs, auxiliary space, and expected `O(1)` hashing.
- The “name the input first” instruction is a good habit: `n`, `V/E`, or grid dimensions before cost.

### 1.2 What was unclear, incomplete, or pedagogically weak

- There is no worked code example. The learner is told that a loop over `n` is linear, but never sees a concrete function whose operations can be counted.
- The claim “these four observations cover most interview code” is overgeneralized. It hides multiple input dimensions, triangular inner loops, and non-constant loop bodies.
- The notation table is intuitive but not formal. It never states the constants and threshold `n0`, so a learner may think `O`, `Ω`, and `Θ` are merely informal synonyms for “upper,” “lower,” and “tight.”
- Space complexity gets one bullet. There is no worked distinction between auxiliary space, total space, and recursion depth.
- “Nested loops multiply” is stated without the qualification that this is true when the inner loop count is independent of the outer index; a triangular loop does not simply multiply to `n^2`.

### 1.3 Structural changes that improved the learning sequence

The revised draft moves from a concrete function (`find_max`) to notation, then to growth patterns, then to an analysis procedure, then to qualifications. This is a better inductive sequence: the learner has an operation to count before encountering symbols.

The added growth-pattern table is useful because it turns several isolated observations into a lookup of code shapes. The final qualifications section preserves the original’s best material.

The sequence is not perfect: the notation section still arrives before the learner has seen a multi-dimensional input, and the formal definition is still absent. A compact definition box after the table would close that gap.

### 1.4 Examples added, modified, or made more explanatory

- **Added:** `find_max` code and the observation that one comparison per element gives `Theta(n)`.
- **Added:** a table of common growth patterns, including sequential loops, nested loops, halving, and comparison sorting.
- **Added:** explicit auxiliary-space examples: a few variables `O(1)`, a list `O(n)`, recursion stack `O(h)`.
- **Retained:** the four traps, with slightly more explanation.

The `find_max` example is a genuine improvement because it connects “growth” to a count of comparisons. It is also incomplete: `nums[0]` raises `IndexError` on an empty list, and the draft does not state a non-empty precondition.

### 1.5 Conceptual distinctions that became clearer

- Asymptotic bound vs best/average/worst case.
- Auxiliary space vs total space.
- Expected `O(1)` vs unconditional worst-case `O(1)`.
- Constant factors vs asymptotic growth.
- Code-shape pattern vs automatic complexity rule.

The revised draft also improves the distinction between “a loop runs `n` times” and “the loop body costs something.” It does not fully state the latter, but the `find_max` example makes it visible.

### 1.6 Technical corrections needed

1. **State the precondition for `find_max`.** Either reject an empty list explicitly or define a sentinel result. The current code raises `IndexError`.
2. **Qualify the growth-pattern table.** “One loop over `n` elements” is `Theta(n)` only when the body is `O(1)`; “nested loops multiply” is not universal for triangular or data-dependent inner bounds.
3. **Add a compact formal definition.** For each of `O`, `Ω`, `Θ`, state “there exist constants … for all sufficiently large `n`.” The intuition table can remain, but the formal condition should be present.
4. **Separate time and space in the analysis procedure.** The draft does, but the space discussion should explicitly say that recursion depth and heap allocations are different contributors.
5. **Avoid “cover most interview code.”** Replace with a qualified statement about common patterns and their assumptions.

### 1.7 Which changes improved learner understanding, not merely prose

- The `find_max` example: yes. It gives the learner a concrete cost to count.
- The growth-pattern table: mostly yes. It supports pattern recognition, provided the caveats are kept.
- The added “purpose of complexity analysis” closing paragraph: partly prose polish; it restates the summary without adding a new mechanism. It is harmless but not the main improvement.
- The empty-input issue is a case where better prose concealed a boundary defect. This is exactly why revised drafts must be checked independently.

### 1.8 Residual issues in the revised draft

- `find_max` has no empty-list contract.
- No formal `O/Ω/Θ` definition with constants and `n0`.
- The table’s `Theta(n)` and `Theta(n^2)` entries need “constant-time body” / “independent inner bound” qualifiers.
- “Recursion stack may contribute `O(h)`” is correct, but `h` must be defined as maximum depth.
- The revised draft does not mention multiple input dimensions (`n + m`) in the growth table, even though it mentions independent dimensions in the method.

### 1.9 Decision

Adopt the revised structure and the `find_max` example. Add a non-empty precondition, a formal definition box, and qualifiers to the pattern table. Do not adopt the “purpose” closing paragraph as a substitute for a precise limit statement.

---

## 2. `TP-000004` — Recursion Tree / Master Theorem

### 2.1 What was already good in the original

- The recurrence is introduced as a cost equation for actual recursive code, not as an abstract formula.
- The `a`, `b`, `f(n)` table is compact and usable.
- The instruction to build the tree before applying the theorem is pedagogically sound.
- The failure modes are strong: uneven splits, subtract-and-conquer, polynomial gap, floors/ceilings, and the separation of time from auxiliary space.
- The final line — “a theorem applied to the wrong recurrence is just a confident wrong answer” — is a good reusable warning.

### 2.2 What was unclear, incomplete, or pedagogically weak

- The original says the tree has about `log_b n` levels and that leaves contribute `n^{log_b a}`, but it never shows a level-by-level sum. The learner is told the result rather than seeing why every level costs `Theta(n)` for merge sort.
- The Master Theorem’s standard assumptions are not stated: `a >= 1`, `b > 1`, asymptotically positive `f`, a base case, and the regularity condition for case 3.
- The base case `T(1) = Theta(1)` is missing from the merge-sort recurrence.
- “Floors and ceilings usually change constants, not the asymptotic class” is true but needs the qualification that the recurrence must still be well-founded and the base case stated.
- Binary search is mentioned in one sentence; the contrast between one subproblem and two subproblems could be more explicit.

### 2.3 Structural changes that improved the learning sequence

The revised draft adds:

1. the merge-sort recurrence with a plain-language reading of each term;
2. a level table showing `2^d` subproblems of size `n/2^d` and total work `Theta(n)`;
3. the multiplication that explains why each level is linear;
4. the `n^{log_b a}` benchmark;
5. the three cases with merge sort and binary search as applications;
6. a section on when the shortcut does not apply.

This is a stronger “why before theorem” sequence. The level table is the single best addition: it converts the recurrence into an observable sum.

### 2.4 Examples added, modified, or made more explanatory

- **Added:** merge sort’s recurrence and its interpretation.
- **Added:** a recursion-tree table for levels 0, 1, 2, and `d`.
- **Added:** the arithmetic `2^d · n/2^d = n`.
- **Added:** binary search as a one-subproblem contrast.
- **Retained:** uneven split and subtract-and-conquer as non-applicable cases.

The draft still does not include a full code example for merge sort; that is acceptable for a cost-analysis article, but a short pseudocode fragment would make the recurrence less abstract.

### 2.5 Conceptual distinctions that became clearer

- Recursion tree as an explanation vs Master Theorem as a shortcut.
- Number of subproblems `a` vs shrink factor `b` vs local work `f(n)`.
- Root-dominated vs balanced vs leaf-dominated cases.
- Time analysis vs auxiliary-space analysis.
- Standard-form recurrence vs uneven split / subtract-and-conquer.

The revised draft also makes the “leaves contribute” idea more concrete by tying it to the number of leaves and the benchmark `n^{log_b a}`.

### 2.6 Technical corrections needed

1. **State the base case.** For merge sort, add `T(1) = Theta(1)` (or a small constant) before solving the recurrence.
2. **State the Master Theorem assumptions.** At minimum: `a >= 1`, `b > 1`, `f(n)` asymptotically positive, and the regularity condition for case 3. The draft says “under the standard Master Theorem assumptions,” but does not list them.
3. **Qualify the recursion-tree level count.** For `n = b^k`, the idealized tree has `k + 1` levels. For arbitrary input sizes with floor/ceiling splits, the height is `Theta(log_b n)`; do not present `log_b n + 1` as an exact universal level count.
4. **Use the exact recurrence for merge sort.** For `n > 1`, the exact split is `T(n) = T(floor(n/2)) + T(ceil(n/2)) + Theta(n)`, with a stated base case. The simplified `T(n) = 2T(n/2) + Theta(n)` is an asymptotic model that ignores floor/ceiling distinctions; it is not an exact recurrence for every `n`. Explain this distinction rather than using `2T(floor(n/2))`, which would incorrectly model both halves as the floor-sized subproblem.
5. **Do not name-drop Akra–Bazzi without its conditions.** It is a valid next tool, but it has its own assumptions; a one-line mention is acceptable only as a pointer.

### 2.7 Which changes improved learner understanding, not merely prose

- The level table and the multiplication: strongly yes. They make the `n log n` result derivable rather than memorized.
- The binary-search contrast: yes. It shows the role of `a = 1`.
- The “when the shortcut does not apply” section: yes, though it could use one fully worked tree for the uneven split.
- The added summary is useful but mostly restates the original.

### 2.8 Residual issues in the revised draft

- No explicit base case.
- No explicit list of Master Theorem assumptions.
- The level count is stated as exact when it is only exact for idealized `n = b^k`; for arbitrary sizes the height should be given as `Theta(log_b n)`.
- The recursion-tree table assumes a balanced tree; this is correct for the simplified merge-sort recurrence but should be stated.
- The draft says “the leaves contribute the `n^{log_b a}` term” but does not derive the number of leaves; a one-line derivation would help.

### 2.9 Decision

Adopt the revised structure, especially the level table and binary-search contrast. Add a compact assumptions box, the base case, the exact floor/ceil recurrence alongside the simplified model, and a correct asymptotic height qualification. Keep Akra–Bazzi as a deferred pointer, not a central claim.

---

## 3. `TP-000055` — Classic Binary Search / Lower Bound / Upper Bound

### 3.1 What was already good in the original

- The invariant is placed at the center: binary search is range maintenance, not a lucky midpoint.
- The half-open `[lo, hi)` convention is stated with the three facts that make the discard rule safe.
- The return-value table is excellent: it shows first duplicate, insertion point, past-the-end, and empty input.
- The failure modes are specific and actionable: mixing bounds, `hi = mid - 1`, returning `-1`, unsorted input.
- The canonical lower-bound code is clean and matches the Lab contract.

### 3.2 What was unclear, incomplete, or pedagogically weak

- The title promises **Upper Bound**, but the article only implements lower bound. This is a direct scope defect, not a stylistic gap.
- There is no classic equality search contract. A learner may think “binary search” and “lower bound” are interchangeable.
- The article does not show the one-line code difference between lower and upper bound; without it, the relationship is easy to miss.
- There is no duplicate-focused example that shows lower bound, upper bound, and the equal range together.
- The precondition “sorted” appears at the end; it should frame the entire article.

### 3.3 Structural changes that improved the learning sequence

The revised draft:

1. starts with sortedness and the discard rule;
2. presents three search goals in one table;
3. states the shared half-open invariant for lower and upper bound;
4. shows both implementations side by side;
5. works a duplicate example with lower bound, upper bound, equal range, and classic search;
6. derives classic equality search from lower bound;
7. closes with common mistakes and complexity.

This is the strongest structural revision of the four. It turns three separate procedures into one invariant with three contracts. The learner no longer has to memorize unrelated templates.

### 3.4 Examples added, modified, or made more explanatory

- **Added:** sorted-array opening example with target 5 and midpoint 8.
- **Added:** lower bound, upper bound, equal range, and classic search on `[1, 3, 3, 5, 8, 8, 12]`.
- **Added:** classic equality search implemented via `lower_bound`.
- **Retained:** return-value table and common failures.
- **Improved:** the code difference is reduced to `<` vs `<=`.

The duplicate example is the key improvement. An array of distinct values would not distinguish lower from upper bound; duplicates make the boundary visible.

### 3.5 Conceptual distinctions that became clearer

- Classic equality search vs lower bound vs upper bound.
- First equal element vs position after the last equal element.
- Insertion position vs `-1` sentinel.
- Half-open `[lo, hi)` vs inclusive bounds.
- The first matching index vs any matching index.
- The invariant as the reason for the update rule, not a post-hoc explanation.

### 3.6 Technical corrections needed

No technical error was found in the revised lower/upper bound code or the duplicate example. The necessary correction is scope completion, which the draft performs.

Small improvements:

1. Add a target smaller than every element (`lower = upper = 0`) to the worked table.
2. State explicitly that `upper_bound` returns the first index with `nums[i] > target`, not the last equal index.
3. Distinguish “classic search may return any matching index” from “the lower-bound implementation returns the first matching index.”
4. State the sortedness precondition before the first example, not only in the closing paragraph.

### 3.7 Which changes improved learner understanding, not merely prose

- The shared invariant: strongly yes. It explains why one comparison change shifts the boundary.
- The duplicate example: strongly yes. It makes the three contracts observable.
- The classic-search derivation: yes. It connects a familiar procedure to the boundary-search family.
- The sorted-array opening: yes, because it motivates why discarding is valid.

### 3.8 Residual issues in the revised draft

- No example for target below all values.
- The table labels classic search’s predicate as “Equality”; the wording “predicate boundary” is slightly forced for equality search, which is not a boundary search in the same sense.
- The invariant is stated for lower and upper bound, but the proof that each branch preserves it is not worked line by line; the article shows the invariant and code, which is likely sufficient for this level.
- The code uses `lower_bound` before `binary_search`; the order is logical but the learner should be told that `binary_search` is a wrapper, not a separate algorithm.

### 3.9 Decision

Adopt nearly as written. Add the below-all target, make the upper-bound return contract explicit, and keep the original canonical lower-bound Lab contract untouched.

---

## 4. `TP-000114` — DFS / BFS / Connected Components / Cycle Detection

### 4.1 What was already good in the original

- The summary’s “same `O(V+E)` budget in different shapes” is a strong framing.
- The representation section distinguishes adjacency list, matrix, and edge list by cost and use.
- The DFS/BFS table is compact and decision-oriented.
- The component-counting steps are correct and include isolated vertices.
- The correctness notes include the two highest-value rules: mark on discovery, and use an in-progress state for directed cycles.

### 4.2 What was unclear, incomplete, or pedagogically weak

- The title promises **Cycle Detection**, but the body gives it one note. The revised draft correctly treats this as a scope gap.
- There is no BFS queue trace, so “level by level” remains a slogan.
- The memory row says `O(h)` and `O(w)` without defining `h` or `w` or giving worst-case bounds.
- The article does not show a directed graph cycle example; the three-state rule is stated but not exercised.
- “A tree is a connected acyclic graph” is true for an undirected tree, but the article should not let the learner generalize that definition to directed graphs.
- Connected components are defined without saying “undirected”; in directed graphs, “connected” splits into weak and strong connectivity.

### 4.3 Structural changes that improved the learning sequence

The revised draft:

1. establishes adjacency-list representation and its cost;
2. defines frontier and visited set;
3. contrasts DFS and BFS by frontier, shape, shortest-path guarantee, and memory;
4. adds a BFS distance trace;
5. states mark-on-discovery as an operational rule;
6. counts components with DFS;
7. gives undirected and directed cycle-detection rules, including multigraph parent-edge identity;
8. closes with complexity and weighted-graph boundaries.

This is a better order because it teaches the traversal mechanism before the correctness rules. The BFS trace and mark-on-discovery section are the main pedagogical additions.

### 4.4 Examples added, modified, or made more explanatory

- **Added:** an undirected graph with a BFS queue trace.
- **Added:** a step-by-step queue evolution showing distance layers.
- **Added:** explicit directed-cycle states: unvisited, visiting, finished.
- **Added:** multigraph caveat about parent-edge identity.
- **Improved:** BFS frontier worst case is stated as `O(V)` later in the article.
- **Retained:** component-counting steps and the original canonical example.

The BFS trace is useful, but the graph diagram is visually ambiguous: the vertical bars can be read as `A–C` and `B–E`, yet the edge set is not labeled. The trace `[C, D, E]` after processing `B` only works if `B–E` is an edge. The article should list the edges explicitly.

### 4.5 Conceptual distinctions that became clearer

- DFS vs BFS: frontier, exploration shape, shortest-path guarantee, memory.
- Discovered vs processed vs finished.
- Mark on discovery vs mark on pop.
- Undirected parent exception vs directed three-state cycle detection.
- Simple graph vs multigraph.
- Unweighted BFS vs weighted Dijkstra.
- Full-graph traversal vs reachable-component traversal.

### 4.6 Technical corrections needed

1. **Label the graph edges.** The BFS trace depends on the exact edge set; the ASCII diagram is not enough.
2. **Say “undirected” in the connected-component definition.** A connected component is an undirected-graph notion; directed graphs need weak/strong connectivity.
3. **Define `w` and `h`.** In the DFS/BFS table, `h` is maximum DFS depth and `w` is frontier width; both can be `O(V)` in the worst case.
4. **Qualify the tree definition.** A tree is a connected acyclic undirected graph; do not let the learner apply it to directed graphs without saying so.
5. **Add a directed cycle trace.** The three-state rule is correct but abstract; one small example would make it concrete.
6. **Keep the multigraph caveat after the simple-graph rule.** It is correct and appropriately advanced, but it should not obscure the basic parent rule.

### 4.7 Which changes improved learner understanding, not merely prose

- The BFS queue trace: strongly yes. It makes “level by level” observable.
- Mark-on-discovery: strongly yes. It explains duplicate frontier entries rather than merely forbidding them.
- The directed three-state rule: yes, but it needs a worked example.
- The multigraph caveat: useful, but advanced; place it after the core rule.
- The “same budget, different shapes” framing is retained and still effective.

### 4.8 Residual issues in the revised draft

- The graph diagram is ambiguous about `B–E`.
- “Connected component” is not qualified as undirected.
- The table’s `O(w)` is not defined at the point of use.
- No directed cycle trace.
- The article says “A tree is a connected acyclic graph” without “undirected.”
- The revised draft does not show a full component-counting code block, relying on the canonical example; that is acceptable if the prose steps are precise, but a short code excerpt would reduce the gap between rule and implementation.

### 4.9 Decision

Adopt the revised structure and the BFS/cycle-detection additions. Fix the graph diagram, qualify the graph class, define `h/w`, and add one directed cycle trace. Keep the canonical `count_components` Lab contract unchanged.

---

## Cross-article synthesis

### What the revisions consistently did well

1. **They added a concrete trace where the original had a slogan.** `find_max`, the merge-sort level table, the duplicate lower/upper example, and the BFS queue trace all turn a claim into an observable state.
2. **They turned hidden contracts into visible ones.** The strongest example is `TP-000055`: one invariant, three return contracts.
3. **They repaired title/scope gaps.** `TP-000055` now teaches upper bound; `TP-000114` now teaches cycle detection beyond a note.
4. **They separated concepts that learners commonly merge.** Asymptotic bound vs case; tree vs theorem; lower vs upper; DFS vs BFS; visited vs processed.
5. **They preserved the original’s best warnings.** Constants, auxiliary space, theorem applicability, mark-on-discovery, and weighted-graph limits survived.

### What the revisions did not fix automatically

1. **Unstated preconditions.** `find_max` still assumes a non-empty list; the Master Theorem still lacks a listed base case and assumptions; graph components still assume undirected graphs.
2. **Overgeneralized prose.** “Cover most interview code” and similar claims remain dangerous even in better prose.
3. **Ambiguous examples.** A diagram or table can look explanatory while depending on an unstated edge or convention.
4. **Advanced name-dropping.** Akra–Bazzi and multigraphs are valid, but they need their own conditions or a clear “deferred” label.

### Technical corrections table

| Draft | Issue | Severity | Correction |
|---|---|---|---|
| `TP-000001` | `find_max` crashes on empty input; no precondition | Medium | State/reject non-empty input; or define empty behavior |
| `TP-000001` | Growth table assumes constant-time loop bodies / independent inner bounds | Medium | Add qualifiers |
| `TP-000001` | No formal `O/Ω/Θ` definition | Medium | Add constants + `n0` definition |
| `TP-000004` | Base case missing | Medium | Add `T(1) = Θ(1)` |
| `TP-000004` | Master Theorem assumptions implicit | High | List `a≥1`, `b>1`, positive `f`, regularity |
| `TP-000004` | Exact recurrence misstated if `2T(floor(n/2))` is used | High | Use `T(n)=T(floor(n/2))+T(ceil(n/2))+Θ(n)`; keep `2T(n/2)+Θ(n)` as the simplified asymptotic model |
| `TP-000004` | Exact universal level count implied | Low | Say `k+1` levels for idealized `n=b^k`; arbitrary height is `Θ(log_b n)` |
| `TP-000055` | No technical error found | — | Adopt; add below-all target for completeness |
| `TP-000114` | BFS diagram ambiguous about `B–E` | Medium | List edges explicitly |
| `TP-000114` | “Connected component” not qualified as undirected | Medium | Say undirected; distinguish directed connectivity |
| `TP-000114` | `O(w)` undefined at point of use | Low | Define frontier width; worst case `O(V)` |
| `TP-000114` | No directed cycle trace | Medium | Add one three-state example |

## Editorial conclusion

The revised drafts are **better teaching sequences**, not merely better prose. The changes worth keeping are the ones that make a mechanism, contract, or boundary visible. The changes still needing correction are the ones where a fluent sentence hides an assumption.

This is the standard the playbook encodes: **concrete mechanism → named abstraction → explicit contract → worked boundary → proof or complexity → limits**.
