# Editorial Checklist — DSA Topic Articles

Use this before submitting any new or revised Topic Article. A checked box needs **evidence**, not an impression. The checklist is designed to catch conceptual and pedagogical defects; it is not a formatting score.

## 1. Scope and identity

- [ ] **Record ID preserved.** The article still belongs to the same `TP-` record and does not create a new Topic.
- [ ] **Title promise fulfilled.** Every named concept in the title is taught at the promised depth. If the title promises “Lower Bound / Upper Bound,” both are explained and worked through. If it promises “Cycle Detection,” cycle detection has more than a passing mention.
- [ ] **Intended scope preserved.** The revision does not expand into later Topics or silently add a new curriculum contract.
- [ ] **Curriculum order respected.** Prerequisites are available before the article; forward references are avoided or made self-contained.
- [ ] **Integration contracts untouched.** Canonical example IDs, Lab function names, Lab cases, visualizer keys, and application integration remain unchanged.
- [ ] **Application source untouched.** No edit to `dsa_roadmap.html`, `publish/index.html`, storage, or runtime behavior.

**Evidence:** record ID, title, prerequisite list, diff of application files, and a statement of what was intentionally not changed.

## 2. Conceptual progression

- [ ] **Concrete before abstract.** The learner sees an operation, trace, code fragment, or small example before the formal definition.
- [ ] **One core mental model per section.** Each section has a distinct learning move; sections are not arbitrary subdivisions.
- [ ] **No unexplained jump.** Every transition from example to definition, or from code to proof, is stated.
- [ ] **Prerequisite terms defined or recalled.** A learner at the intended level can follow without guessing a term.
- [ ] **The article earns its length.** Removing a paragraph would lose reasoning, an example, or a boundary; it is not merely stylistic padding.
- [ ] **The ending adds a limit, synthesis, or reusable rule.** It does not repeat the summary or end with generic encouragement.

**Evidence:** section-by-section “after this section, the learner can…” statements; a marked transition sentence for each major abstraction.

## 3. Mathematical and algorithmic accuracy

- [ ] **Definitions and assumptions explicit.** Input domain, size parameters, sortedness, graph class, weights, emptiness, duplicates, and model of computation are stated where relevant.
- [ ] **Algorithm behavior precise.** Loop bounds, interval conventions, update rules, and return values match the code.
- [ ] **Similar concepts distinguished.** At least the relevant pair is separated: `O/Ω/Θ` vs cases; auxiliary vs total space; lower vs upper bound; DFS vs BFS; visited vs processed; undirected parent rule vs directed three-state rule.
- [ ] **Complexity follows the implementation.** The bound names the actual representation and loop body; adjacency list vs matrix, hashing, recursion stack, and component-only traversal are handled correctly.
- [ ] **Proof obligations complete when proof is claimed.** A loop invariant proof labels and gives explicit evidence for four obligations: initiation; maintenance; termination/progress; exit implication. Initiation, maintenance, and exit implication establish partial correctness. Termination/progress establishes termination; partial correctness plus termination establishes total correctness. Mathematical induction separately states its base case, inductive step, and conclusion; induction alone does not prove program termination. The Master Theorem includes its conditions and base case.
- [ ] **No theorem applied outside its conditions.** Recurrence shape, regularity condition, sortedness, nonnegative weights, and graph simplicity are checked before use.
- [ ] **Numerical check performed.** At least one small instance is hand-traced; floor/ceiling and off-by-one effects are checked.
- [ ] **Tight vs upper bound stated correctly.** `Θ` is used only when both bounds are established; `O` is not presented as a tight bound.

**Evidence:** a short “assumptions” block; a hand trace; a code/prose consistency check; for proofs, the four obligations labeled.

## 4. Examples and Python

- [ ] **The main example exposes a decision point.** It is not just an input that produces the expected output.
- [ ] **Intermediate states are traced.** The state that carries the invariant is shown: `lo/hi/mid`, `best`, queue, stack, visited set, recursion depth, or DP cell.
- [ ] **At least one boundary case is used where it teaches something.** Empty, singleton, duplicates, missing target, disconnected vertex, cycle, parallel edge, or uneven split.
- [ ] **Python is readable and idiomatic.** Names are clear; control flow is direct; no clever one-liner hides the mechanism.
- [ ] **Preconditions are enforced or stated.** For example, `find_max` must reject or document an empty list; sorted search must state sortedness.
- [ ] **Code and explanation agree.** The prose describes the same branches, variables, and return contract as the code.
- [ ] **Canonical example and Lab cases remain compatible.** If teaching code is shown, it does not silently replace the Lab function or change case expectations.
- [ ] **Expected outputs are correct.** Every table entry and trace value has been checked.

**Evidence:** trace table; code block; edge-case list; comparison against the canonical example/Lab contract.

## 5. Pedagogy

- [ ] **Common misconceptions addressed.** The article names at least the misconception that the Topic most often produces, and gives a discriminating example.
- [ ] **Applicability and non-applicability stated.** The learner knows when the technique works and what assumption breaks it.
- [ ] **Advanced details are deferred until the core is secure.** Akra–Bazzi, multigraph edge identities, and similar caveats appear after the main mechanism, not before it.
- [ ] **No important reasoning omitted for brevity.** The article may be concise, but it does not skip the “why” that makes the result reproducible.
- [ ] **Cognitive load is controlled.** Tables compare decisions, not paragraphs; notation is introduced once; the learner is not asked to hold too many new symbols at once.

**Evidence:** misconception/correction pair; a “when not to use” paragraph; a list of deferred advanced details.

## 6. Style and terminology

- [ ] **Terminology is consistent with related Topics.** The same object is not called “visited” in one paragraph and “processed” in another unless the difference is defined.
- [ ] **Notation is stable.** `n`, `V`, `E`, `lo`, `hi`, `mid`, `a`, `b`, `f(n)` keep one meaning.
- [ ] **No generic introduction or conclusion.** The opening starts with the problem or mechanism; the ending provides a limit or synthesis.
- [ ] **No false universals or marketing language.** “Always,” “never,” “optimal,” and “best” are used only when literally justified.
- [ ] **Bold and headings carry distinctions.** Emphasis marks the concept the learner must retain, not decorative phrases.

**Evidence:** terminology list; notation table; a read-through for generic filler.

## 7. Separate editorial proposal

- [ ] **The revision is submitted as a separate file.** It is not integrated into the app or published bundle.
- [ ] **The comparison to the original is documented.** The author states what was already good, what was weak, and what changed.
- [ ] **Unverifiable claims are labeled.** The author says which technical claims could not be confirmed from the source rather than inventing certainty.
- [ ] **Feedback is converted into principles.** Editorial comments are not copied as one-off rules; reusable lessons are added to the playbook.

**Evidence:** editorial file path; comparison report; uncertainty list; playbook revision-log entry.

## Final reviewer questions

Before submission, answer these in one sentence each:

1. What can the learner do after reading that they could not do before?
2. What is the single most important invariant or distinction, and where is it made unavoidable?
3. Which example would fail if the key assumption were removed?
4. Which claim is not proven by the article, and is that limitation stated?
5. What did I change merely because it sounded better, and should I revert it?

If any answer is “I do not know,” the article is not ready for editorial review.
