# Stage 10B — Correction Summary

**Basis:** independent review corrections and the final proof-standard consistency review, both received 2026-11-27. This is a targeted correction round, not a new editorial rewrite.  
**Scope:** editorial files only. No application source, canonical example, Lab case, visualizer, curriculum identity, storage code, or published output was changed.

## Changes made

### 1. Merge-sort recurrence

**File:** `editorial/stage10b/comparison_report.md`, section 2.6 and technical-corrections table.

The incorrect exact form `T(n) = 2T(floor(n/2)) + Θ(n)` was removed. The exact split is now stated as:

\[
T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + \Theta(n)
\]

The report retains \(T(n) = 2T(n/2) + \Theta(n)\) as the simplified asymptotic model and explains why it is not an exact recurrence for every `n`. The distinction between the exact split and the simplified model is now explicit.

### 2. Recursion-tree level count

**File:** `editorial/stage10b/comparison_report.md`, sections 2.6, 2.8, 2.9, and the technical table.

The report now states:

- for idealized `n = b^k`, the tree has `k + 1` levels;
- for arbitrary input sizes with floor/ceiling splits, the height is `Θ(log_b n)`;
- `log_b n + 1` is not presented as an exact universal level count.

### 3. Proof-obligation terminology

**Files:** `editorial/EDITORIAL_PLAYBOOK.md`, `editorial/EDITORIAL_CHECKLIST.md`, `editorial/stage10b/calibration_tp-000006.md`.

The three documents now use the same four obligations:

1. Initiation.
2. Maintenance.
3. Termination/progress.
4. Exit implication.

The explanation is consistent:

- initiation, maintenance, and exit implication establish partial correctness;
- termination/progress establishes that the loop actually exits;
- partial correctness plus termination gives total correctness.

Initiation and maintenance alone do not establish partial correctness. Termination/progress and exit implication alone do not establish total correctness.

### 4. Induction explanation

**Files:** `editorial/EDITORIAL_PLAYBOOK.md`, `editorial/stage10b/calibration_tp-000006.md`.

The documents now distinguish mathematical induction from operational termination:

- induction proves a predicate for every finite `k` in its range;
- induction does not prove that program execution reaches the exit;
- progress/termination is a separate program obligation;
- the `find_max` and `first_occurrence` proofs label this distinction explicitly.

### 4a. Final proof-standard consistency fix

**Files:** `editorial/EDITORIAL_PLAYBOOK.md`, `editorial/EDITORIAL_CHECKLIST.md`, `editorial/stage10b/calibration_tp-000006.md`, `editorial/stage10b/CORRECTION_SUMMARY.md`.

The final review found that the documents still stated the partial/total relationship incorrectly: they claimed initiation plus maintenance alone established partial correctness, and termination/progress plus exit implication alone established total correctness. Both claims were wrong. The corrected relationship is now:

- initiation + maintenance + exit implication = partial correctness;
- termination/progress = termination;
- partial correctness + termination = total correctness.

The `find_max` termination paragraph now says explicitly that it proves only loop exit, not the returned maximum. The `first_occurrence` exit implication now has two explicit cases: target found and search exhausted. The reusable template now states which steps support partial correctness and which support termination. A full consistency search and source excerpts are in `FINAL_PROOF_STANDARD_REPORT.md`.

### 5. Calibration test evidence

**File:** `editorial/stage10b/calibration_tp-000006.md`; **evidence:** `editorial/stage10b/verification_evidence.md`.

Added a compact table for `first_occurrence` covering:

- empty list;
- first-position match;
- duplicate match;
- missing target;
- last-position match.

The implementation was retained. The test table records expected and observed values; the actual command and full Python output are in `verification_evidence.md`.

### 6. Revised-draft input evidence

**File:** `editorial/stage10b/INPUT_EVIDENCE.md`; **snapshot:** `editorial/stage10b/inputs/revised_pilot_drafts.md`.

Added:

- the exact attachment URL and original filename;
- a saved 488-line snapshot of the four revised pilot drafts;
- SHA-256 `A85AFD76090E7B00566BFAF91F49D07B950F99D62493FC3CC1FFBDF474B5AE85`;
- revision identifier `pilot-rev-A85AFD76` (content digest, because the attachment had no explicit revision ID);
- line ranges for each of the four drafts;
- the full-read pagination record (`0–4535 / 4535`).

### 7. Repository integrity evidence

**File:** `editorial/stage10b/INTEGRITY_EVIDENCE.md`.

Added the actual checks and outputs:

- application source: 3,140,788 bytes; SHA-256 `7BCFA64065AAF466075FD840C43D8EE4D37F5DB0BF4E987574DF433573441A29`;
- published bundle: 2,763,152 bytes; SHA-256 `C012710833EDB7FF312B0186BFB16912874722B0918FBDEF8CFD54065A063047`;
- `node tools/check-topic-articles.mjs`: 50 authored / 235 curriculum; 38 examples / 229 cases;
- `node tools/check-knowledge-graph.mjs`: 63 relations / 50 nodes; types 9/23/21/10; components 33/14/3;
- visualizer registry: 2 entries, `TP-000055` and `TP-000114`;
- **no `.git` directory**: no `git diff` or commit history exists. The evidence is hash- and filesystem-based, not an asserted Git diff.

## Actual Python verification

Runtime: Python 3.13.18. Full command and output: `editorial/stage10b/verification_evidence.md`.

Summary:

```text
find_max([3, 1, 4, 1, 5]) = 5
find_max([-5, -2, -9]) = -2
find_max([7]) = 7
find_max([2, 2, 2]) = 2
find_max([]) -> ValueError: find_max requires a non-empty list

PASS | empty list
PASS | first-position match
PASS | duplicate match
PASS | missing target
PASS | last-position match
```

The tests support the examples; they do not replace the invariant proof.

## Remaining uncertainties

1. **Formal proof level.** The calibration article uses informal but rigorous invariant reasoning, not Hoare triples. Whether the curriculum expects formal pre/postcondition logic at Phase 00 is still unconfirmed.
2. **Title-overpromise policy.** When a title promises more than the current body, should the editor add the promised material or narrow the title? I treated adding the promised material as the safer preservation of Topic identity, but this is an editorial policy decision.
3. **Example freedom.** `find_max` and `first_occurrence` are new editorial examples, not canonical Lab examples. Whether concept articles may introduce non-canonical examples is not confirmed.
4. **Code-to-prose ratio.** The calibration article adds runnable Python to a Topic that originally had no code. A pseudocode alternative might be preferred for Phase 00.
5. **Difficulty ceiling.** Multigraph parent-edge identity, Akra–Bazzi, and strong induction are correct but advanced; their placement in main text versus notes is not fully settled.
6. **Empty-input convention.** `find_max` raises `ValueError`; this is a teaching contract, not an application-wide convention.

## Overall Project Roadmap Status

- **Application version:** `4.24.0`; source and published hashes unchanged in this round.
- **Completed implementation stages:** foundational architecture through v4.14; Topic Article/Practice Lab foundation; controlled expansion through Stage 9B CP3 (50 articles / 38 examples / 229 cases); Knowledge Graph foundation and CP3 expansion; Stage 12 Interactive Algorithm Visualizer MVP (2 demos).
- **Completed editorial stages:** Stage 10A source extraction and handoff; Stage 10B pilot comparison, playbook/checklist, and `TP-000006` calibration proposal.
- **Current Stage 10 status:** the independent-review corrections are applied; the playbook and calibration are still editorial proposals, not an integrated production standard. No article is integrated into the app.
- **What remains before the first production batch:** editorial-director sign-off on the corrected playbook/checklist; a production batch selection; a decision on title/scope and non-canonical-example policy; an integration review that preserves record IDs, examples, Lab cases and visualizers; a post-integration verification run; and explicit authorization before any publish rebuild.
- **Roadmap priority change:** none. Stage 12 remains the completed implementation baseline. The next work is editorial review and a separately authorized production batch, not a new app feature or a third visualizer demo.
