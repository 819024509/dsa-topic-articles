# Stage 10B — Learning Notes

## What I learned from the four revised drafts

The revisions were not uniformly better because they were longer or smoother. They were better when they changed the learner’s available mental model.

1. **A concrete trace is worth more than a definition.** `TP-000001` became teachable when it showed `find_max`; `TP-000004` became teachable when it showed the per-level cost table; `TP-000055` became teachable when it showed duplicates through lower and upper bound; `TP-000114` became teachable when it showed the BFS queue evolving by distance.

2. **The strongest structural move is often a contract.** `TP-000055` improved because three search procedures became one invariant with three return contracts. The code difference (`<` vs `<=`) became a consequence instead of a memorized trick.

3. **A title is an editorial promise.** The original `TP-000055` and `TP-000114` were not merely “thin” in places; they promised concepts they did not teach. A revision that adds a section is not automatically scope creep when the title already promised that section.

4. **Contrast teaches boundaries.** `O/Ω/Θ` vs cases, lower vs upper bound, DFS vs BFS, visited vs processed. A definition in isolation is easy to memorize and hard to apply. A contrast pair gives the learner a decision.

5. **Assumptions are part of the explanation.** The revised `TP-000001` `find_max` example is a good example, but it crashes on an empty list. The revised `TP-000004` is clearer, but still hides the Master Theorem’s base case and conditions. A fluent draft can still have a boundary defect. This is why the playbook now says “state the assumption before using the theorem” rather than “write a clear theorem section.”

6. **Proof and example do different jobs.** Examples find defects; proofs establish generality. The calibration article uses a buggy `find_max` to motivate the invariant, then a proof to cover all non-empty inputs. Neither the bug nor the proof alone would do both jobs.

## What I now consider the reusable standard

The sequence that held up across all four articles is:

**concrete mechanism → named abstraction → explicit contract → worked boundary → proof or complexity → limits**

The sequence is not a rigid template. A data-structure article may put representation before operations; a proof article may put the contract before the example. But the sequence explains why the revision usually works: the learner first has something to reason about, then receives the vocabulary, then sees the boundary where the vocabulary matters.

## Where I remain uncertain

1. **How formal should Phase 00 be?** The original `TP-000006` is informal. I kept the calibration article informal but rigorous: named invariant, four obligations, hand proof. I am not sure whether the curriculum expects Hoare triples, weakest preconditions, or only this level of proof language.

2. **How much can a title be narrowed?** `TP-000055` could have been narrowed to “Lower Bound” instead of adding upper bound. `TP-000114` could have been narrowed to “DFS/BFS and Components.” The assignment says preserve Topic identity; adding the promised content is the safer editorial move, but it is a scope decision that should be confirmed.

3. **When is a new example acceptable?** The calibration article adds `find_max` and `first_occurrence`, neither of which is a canonical app example. They are editorial examples with no Lab contract. I think that is appropriate for a proof article, but I did not verify whether the curriculum prefers examples tied to existing Lab cases.

4. **How much code belongs in a concept article?** `TP-000006` originally had no code. I added two small functions because the invariant is hard to see without update branches. A different editor might prefer pseudocode. The playbook allows either, but the choice affects readability.

5. **How advanced is too advanced?** Akra–Bazzi, multigraph parent-edge identity, and strong induction are correct and useful, but they can distract from the core. I deferred them to notes or omitted them. I am not fully certain where the curriculum’s difficulty ceiling sits for Phase 00 versus later graph modules.

6. **What is the right empty-input convention?** The calibration article states a non-empty precondition and raises `ValueError`. That is a reasonable teaching contract, but the application may have a different convention. I did not inspect or change any app behavior.

## Questions I would put to the editorial director

1. For Phase 00, is the expected proof style informal invariant reasoning, or should articles introduce Hoare-style pre/postconditions explicitly?
2. When a title overpromises, should the editor add the missing material or narrow the title? Which is considered preserving Topic identity?
3. Are new editorial examples allowed in a revision when the Topic has no canonical example, or should examples always be tied to existing Lab cases?
4. What is the preferred code-to-prose ratio for concept articles: runnable Python, pseudocode, or no code unless the Topic is algorithmic?
5. Which advanced caveats belong in the main article, which belong in a note, and which should be omitted at this curriculum level?

## Current limitation

This package is an editorial proposal. It does not modify `dsa_roadmap.html`, the published bundle, canonical examples, Lab cases, visualizers, curriculum order, or storage. No article has been integrated.
