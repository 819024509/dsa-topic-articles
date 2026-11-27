# Independent Review Instruction — Stage 10C First Production Trial

You are reviewing three proposed Topic Article revisions, not rewriting them and not integrating them. A fluent article is not automatically correct. A checklist-compliant article is not automatically good teaching.

## Read in this order

1. The original articles:
   - `articles/TP-000014.md`
   - `articles/TP-000022.md`
   - `articles/TP-000034.md`
2. The revised articles:
   - `editorial/stage10c/TP-000014.md`
   - `editorial/stage10c/TP-000022.md`
   - `editorial/stage10c/TP-000034.md`
3. `editorial/stage10c/STAGE10C_REPORT.md`
4. The relevant editorial standard:
   - `editorial/EDITORIAL_PLAYBOOK.md`
   - `editorial/EDITORIAL_CHECKLIST.md`
   - `editorial/stage10b/calibration_tp-000006.md`

Use the original articles as the source of truth for Topic identity, original wording, canonical examples, and Lab contracts. The revisions are proposals, not new product data.

## What to verify

### A. Identity and contracts

- Do the revised files preserve the immutable record IDs and module/phase placement?
- For `TP-000014`, is the canonical `gcd_lcm` code and the six Lab cases unchanged?
- For `TP-000034`, is the canonical `reverse_list` code and the six Lab cases unchanged?
- For `TP-000022`, is the absence of a canonical example and Lab contract preserved?
- Did any revision silently change a visualizer, curriculum relationship, or existing example?
- Is merge in `TP-000034` clearly labelled as an instructional addition, not a canonical or Lab contract?

### B. `TP-000014` — mathematical reasoning

- Does the proof of \(\gcd(a,b)=\gcd(b,a\bmod b)\) establish both directions of the divisor-set equality?
- Is the trace consistent with the code, including the 48/18 to 6/0 sequence?
- Does the loop invariant actually explain the returned value, or is it a label?
- Are termination and exit implication separate, with the partial/total relationship correct?
- Is the LCM formula derived, and are the zero and signed cases handled before division?
- Does the extended-Euclid derivation actually produce the recursive coefficient update?
- Are the coefficients tested against \(ax+by=g\), and is non-uniqueness acknowledged?
- Is the complexity claim \(O(\log\min(a,b))\) supported by the Fibonacci worst-case argument, and is the unit-cost model stated?

### C. `TP-000022` — data-structure mechanics

- Does the concrete bucket table actually demonstrate a collision, and does the lookup trace use equality after hashing?
- Does the implementation update an existing key instead of duplicating it?
- Does deletion remove the entry from the chain without corrupting the remaining chain?
- Does resize rehash every entry without double-counting size?
- Is the load factor defined and tied to the expected cost?
- Are expected vs worst-case costs kept distinct?
- Are mutable keys, hash/equality consistency, iteration order, and membership-vs-frequency separated?
- Is Python’s process-randomized string hashing acknowledged where the teaching model uses `hash()`?
- Does the article avoid claiming that the toy implementation is production `dict` behavior?

### D. `TP-000034` — pointer manipulation

- Does the reverse trace show the successor being saved before the link is changed?
- Does the invariant cover the reversed prefix and the still-reachable suffix?
- Are termination/progress and exit implication separate?
- Does the merge trace consume exactly one node per comparison?
- Is the dummy node returned correctly as `dummy.next`?
- Is stability explained by the tie rule, not asserted?
- Are input mutation, node reuse, shared nodes, cycles, and empty/single-node cases addressed?
- Does the article distinguish the core `reverse_nodes` function from the canonical `reverse_list` wrapper?

### E. Teaching quality

- Does the article explain the problem and intuition before formalizing?
- Are intermediate states and decisions visible, rather than only final results?
- Is code explained through its relationship to the algorithm?
- Are complexity bounds derived from the implementation?
- Are important misconceptions corrected, not merely listed?
- Is anything longer than it needs to be, or missing a step that a learner needs?
- Does each article use a structure appropriate to its topic rather than an identical template?

## Output format

Return:

1. **Verdict** — accept, accept with minor revisions, or return for revision.
2. **Must-fix defects** — file/section, exact claim, why it is wrong or incomplete, correction.
3. **Should-fix improvements** — pedagogical or structural, not factual errors.
4. **What genuinely works** — specific teaching mechanisms worth preserving.
5. **Missing evidence or questions** — what should be checked before integration.
6. **Residual uncertainty** — what you could not verify from the available material.

Do not assign a numerical quality score. Do not rewrite the whole articles. Do not modify application files, canonical examples, Lab cases, or visualizers.

## Specific adversarial checks

1. In `TP-000014`, suppose `d` divides `a` and `b`; verify that the proof actually derives `d | r`, and then verify the reverse direction. Do not accept a one-direction argument.
2. Replace `lcm` with `a * b // gcd(a,b)` and identify the failure mode the article warns about.
3. In `TP-000022`, insert two equal keys and check whether size changes; delete a missing key and check the contract.
4. Force a resize and verify every old entry remains retrievable at its new bucket.
5. In `TP-000034`, move `next_node = curr.next` after `curr.next = prev`; identify the exact list suffix that becomes unreachable.
6. In the merge, change `<=` to `<` and explain what happens to stability under equal keys.
7. Remove the dummy node and try to write the merge without a special case for the first head; decide whether the simplification is worth the branch.
