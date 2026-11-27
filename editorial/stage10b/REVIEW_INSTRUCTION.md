# Review Instruction — Stage 10B Editorial Output

You are reviewing an editorial training package, not rewriting it. Your job is to test whether the author understood the editorial standard and applied it accurately. Do not assume that a fluent document is correct, and do not treat the four revised drafts as automatically authoritative.

## Read in this order

1. `editorial/EDITORIAL_PLAYBOOK.md`
2. `editorial/EDITORIAL_CHECKLIST.md`
3. `editorial/stage10b/comparison_report.md`
4. `editorial/stage10b/calibration_tp-000006.md`
5. `editorial/stage10b/CORRECTION_SUMMARY.md`
6. `editorial/stage10b/learning_notes.md`
7. `editorial/stage10b/INPUT_EVIDENCE.md` and `editorial/stage10b/inputs/revised_pilot_drafts.md`
8. `editorial/stage10b/INTEGRITY_EVIDENCE.md` and `editorial/stage10b/verification_evidence.md`

Use the original Topic Articles in the repository root as the source of truth for identity and original wording. The revised drafts are editorial examples; they may contain errors.

## What to verify

### A. Playbook quality

- Does the playbook explain **why** each rule exists, or does it merely list writing tips?
- Are the rules general enough to apply beyond the four pilot articles?
- Does it preserve article-specific flexibility, or does it force one template onto every Topic?
- Does it distinguish instructional improvements from prose polish?
- Are there contradictions between the playbook and the checklist?

### B. Checklist quality

- Can each item be checked with evidence, rather than a subjective impression?
- Does it catch meaningful defects: scope gaps, unstated assumptions, incorrect complexity, broken invariants, weak examples, unsafe code?
- Does it avoid a numerical scoring framework that would create false precision?
- Are any important defects missing?

### C. Comparison report accuracy

For each of `TP-000001`, `TP-000004`, `TP-000055`, and `TP-000114`:

- Is the stated “already good” assessment accurate?
- Is any claimed weakness actually a defect, or merely a stylistic preference?
- Is any claimed technical correction wrong, unnecessary, or incomplete?
- Does the report distinguish a scope defect from a prose defect?
- Does it evaluate learner understanding rather than only prose quality?

Pay particular attention to these claims:

- `TP-000001`: the revised `find_max` example does not handle an empty list; the growth-pattern table assumes constant-time loop bodies and independent inner bounds; no formal `O/Ω/Θ` definition.
- `TP-000004`: the revised draft lacks an explicit base case and a list of Master Theorem assumptions; “approximately `log n` levels” needs precision.
- `TP-000055`: no technical error was found in the revised lower/upper code; check the duplicate example and the below-all target case.
- `TP-000114`: the BFS trace depends on an unstated `B–E` edge; connected components should be qualified as undirected; `O(w)` needs a definition; directed cycle detection needs a worked trace.

### D. Calibration article accuracy

For `TP-000006`:

- Does the article preserve the Topic identity and intended scope?
- Is the `find_max` invariant stated precisely, including the prefix and the `n >= 1` precondition?
- Are initiation, maintenance, termination/progress, and exit implication all proved?
- Does the `n = 1` degenerate case work?
- Is the `first_occurrence` invariant correct for found, not-found, empty, and duplicate cases?
- Is the induction mapping correct, or is it superficial?
- Are the complexity claims separate from the correctness proof and correctly qualified?
- Does the article avoid the original’s forward dependency on `lower_bound`?
- Are the “claims I could not verify” honest and specific, or do they invent certainty?
- Run the two Python functions on at least the cases in the article and report any mismatch.

### E. Integration and boundaries

- Confirm that no application source, canonical example, Lab case, visualizer, curriculum entry, or published bundle was modified.
- Confirm that the calibration article is a separate proposal, not an integration.
- Check that the article does not introduce a new Topic or change a record ID.
- Check that no Lab contract was silently changed.

## Output format

Return a review in this shape:

1. **Verdict** — accept, accept with minor revisions, or return for revision.
2. **Must-fix defects** — each with file/section, the exact claim, why it is wrong or incomplete, and the correction.
3. **Should-fix improvements** — pedagogical or structural issues that are not factual errors.
4. **What is genuinely good** — specific mechanisms or distinctions worth preserving.
5. **Missing evidence or questions** — what the author should verify or ask before the next calibration.
6. **Residual uncertainty** — what you could not verify from the available source.

Do not assign a numerical quality score. Do not rewrite the whole article. Do not add new Topics. Do not modify application files.

## Specific adversarial checks

Use these to avoid a surface-level review:

1. Remove one stated precondition from `find_max` and ask whether the proof still holds.
2. Replace `nums[i] > best` with `nums[i] >= best`; does the invariant still hold? Does the result change?
3. Change `first_occurrence` to return any occurrence; which part of the invariant breaks?
4. In `TP-000055`, change `hi = mid` to `hi = mid - 1`; identify the exact duplicate case that fails.
5. In `TP-000004`, replace `Theta(n)` with `O(n)` in the merge-sort recurrence; does the Master Theorem case still apply?
6. In `TP-000114`, remove the `B–E` edge; which queue trace entries become wrong?
7. In `TP-000001`, replace `nums` with a generator or an empty list; which claims about length and indexing fail?
8. In the playbook, find one rule that would force an unnecessary section if applied mechanically; say how to qualify it.
9. In `TP-000004`, replace the exact `T(floor(n/2)) + T(ceil(n/2))` split with `2T(floor(n/2))`; explain which subproblem is misrepresented. Also test the level-count claim for a non-power-of-two `n`.
10. In `TP-000006`, delete the termination/progress argument while keeping initiation, maintenance, and exit implication; state exactly what correctness claim is lost. Then delete the induction argument and state what remains unproved.
11. Re-run the Python command in `verification_evidence.md` and compare the actual output, not the prose summary. Then compare the remote file SHA-256 with the local file named in the evidence.

## What not to do

- Do not praise the package merely because it is organized.
- Do not treat “more detailed” as “more correct.”
- Do not accept a theorem, complexity bound, or invariant because it appears in a table.
- Do not convert every editorial preference into a universal rule.
- Do not ignore the difference between source identity and editorial improvement.

If the package cannot be verified from the available source, say exactly what is missing rather than inventing an answer.
