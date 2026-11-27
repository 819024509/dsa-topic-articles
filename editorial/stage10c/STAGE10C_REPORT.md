# Stage 10C — First Editorial Production Trial

**Status:** review package, not approved and not integrated.  
**Scope:** three articles only: `TP-000014`, `TP-000022`, `TP-000034`. No application, curriculum, canonical example, Lab case, visualizer, or published bundle was changed.

## 1. Articles and the teaching problem in each

| Topic | Main weakness in the source article | Revision approach |
|---|---|---|
| `TP-000014` — GCD / LCM | The remainder identity is stated before it is proved; the trace is a table without derivation; extended Euclid is described as steps without showing how the coefficients arise; complexity is named but not explained. | Start with the equal-pieces problem, prove the divisor-set identity in both directions, reuse the same trace for Euclid and backward substitution, then derive the recursive coefficient update and the logarithmic bound. |
| `TP-000022` — Hash Table | Collisions are described abstractly; there is no concrete bucket trace, no implementation, and the expected/worst-case distinction is easy to memorize without understanding the load factor. | Build one collision table, show hash narrowing plus equality confirmation, implement separate chaining with resizing, derive expected and worst-case costs from the code, then separate common misconceptions. |
| `TP-000034` — Reverse / Merge | The pointer table and steps are correct but static; there is no iteration-by-iteration trace, no merge implementation, and no invariant explaining why the links remain correct. | Trace the three pointers, save the successor before rewiring, prove the reverse invariant, trace the merge with a dummy node, implement stable merge, and separate mutation/ownership limits. |

## 2. Most meaningful improvements

### `TP-000014`

- The proof now comes from the algorithm’s transformation: every common divisor of \(a,b\) divides \(a-qb\), and every common divisor of \(b,r\) divides \(qb+r\). The equality of divisor sets is the reason the recurrence is valid.
- The 48/18 trace is reused rather than replaced by an unrelated example. The same equations later produce the Bézout coefficients.
- The code is tied to the invariant and to termination: `b` becomes a strictly smaller non-negative integer.
- `lcm` is derived from the prime-exponent view, and the zero case and divide-before-multiply rule are explicit.
- Extended Euclid is taught as backward substitution first, then as the recursive update \(x=y_1\), \(y=x_1-\lfloor a/b\rfloor y_1\).
- Complexity is derived from the Fibonacci worst case instead of asserted.

### `TP-000022`

- A concrete table with bucket 2 holding `10` and `26` makes “hash narrows, equality confirms” visible.
- The implementation exposes the actual mechanics: bucket selection, chain walk, replacement on duplicate keys, deletion, load factor, and rehash.
- The expected \(O(1+\alpha)\) and worst-case \(O(n)\) costs are derived from the chain and resize behavior.
- The article separates “hash collision” from “equal key,” mutable keys from stable keys, and membership from frequency storage.
- It explicitly states that the implementation is a teaching model, not a replacement for Python’s `dict`, and that this Topic has no canonical Lab contract.

### `TP-000034`

- The reverse trace shows `prev`, `curr`, and the saved successor after each rewiring, so the cost of overwriting `curr.next` too early is visible.
- The reverse invariant explains why `prev` is the reversed prefix and `curr` is the unreversed suffix; termination and exit implication are stated separately.
- The merge trace shows the dummy/tail state and the consumption of one node per comparison.
- Stability is tied to the `<=` tie rule, not left as a footnote.
- The article distinguishes node reuse from copying, and documents input ownership and cycle/shared-node limits.

The `TP-000014` writing sample was used as a benchmark for proof-before-code, trace reuse, derived complexity, and a motivated advanced extension. The other two articles use the same standards but different structures; they are not forced into the sample’s section order.

## 3. Technical uncertainties and existing issues

### `TP-000014`

- `gcd(0,0)` and `lcm(0,0)` are conventions, not consequences of the usual definition. The article states the convention and preserves the canonical example’s zero behavior.
- The \(O(\log\min(a,b))\) bound is a unit-cost integer model. For arbitrary-precision integers, bit complexity is a separate question; the article says so.
- Bézout coefficients are not unique. The article checks the identity, not a particular pair.
- The article’s illustrative `gcd`/`lcm` functions are separate from the canonical `gcd_lcm` Lab function. The canonical code and six cases are unchanged.

### `TP-000022`

- Python’s `hash()` is randomized for strings across processes. The teaching table is valid in-process, but a raw hash should not be persisted as a stable external identifier.
- The implementation is separate chaining only. Open addressing is explained qualitatively, not implemented; tombstones and clustering remain outside this article’s code.
- Expected \(O(1)\) depends on uniform hashing and a bounded load factor. Adversarial keys can force the \(O(n)\) worst case.
- There is no canonical example or Lab case for this Topic, so there is no Lab contract to preserve.

### `TP-000034`

- The canonical executable example covers reverse only. Merge is an instructional implementation and has no Lab contract in this revision.
- The merge stability test confirms values, not node provenance; the article states the tie rule that would preserve provenance.
- Cycles and shared nodes are rejected by contract, not detected by the code.
- Recursive reverse is mentioned only as a space-cost alternative; the article does not recommend it for long lists.

## 4. Preserved contracts

| Topic | Record ID / module | Canonical example | Lab cases | Visualizer |
|---|---|---|---|---|
| `TP-000014` | preserved | `TP-000014`, `gcd_lcm` | 6 cases, exact code and JSON preserved | none |
| `TP-000022` | preserved | none | none | none |
| `TP-000034` | preserved | `TP-000034`, `reverse_list` | 6 cases, exact code and JSON preserved | none |

The canonical Python block and JSON block for `TP-000014` and `TP-000034` were compared byte-for-byte after trimming outer whitespace; both match the source export. The section-count metadata in each revised file still describes the source article and is explicitly labelled as such.

## 5. Verification actually performed

**Executed:** Python 3.13.18. The code blocks were extracted from the revised Markdown files and executed; no code was retyped from memory.

```text
TP-000014:
  PASS gcd_lcm(12, 18) = [6, 36]
  PASS gcd_lcm(7, 13) = [1, 91]
  PASS gcd_lcm(0, 5) = [5, 0]
  PASS gcd_lcm(0, 0) = [0, 0]
  PASS gcd_lcm(9, 9) = [9, 9]
  PASS gcd_lcm(-12, 18) = [6, 36]
  extended_gcd(48,18) = (6, -1, 3), identity=True
  extended_gcd(-48,18) = (6, 1, 3), identity=True
  extended_gcd(48,-18), extended_gcd(0,5): identity=True

TP-000022:
  collision lookup 26 = twenty-six
  duplicate update 10 = TEN
  delete 26 = twenty-six
  missing key -> KeyError
  after resize: size = 7, capacity = 16, get 45 = k45, other entries retrievable

TP-000034:
  reverse_list([]) = []
  reverse_list([1]) = [1]
  reverse_list([1, 2]) = [2, 1]
  reverse_list([1, 2, 3, 4, 5]) = [5, 4, 3, 2, 1]
  reverse_list([1, 2, 3, 4]) = [4, 3, 2, 1]
  reverse_list([1, 1, 2]) = [2, 1, 1]
  merge_sorted([1,2,4], [1,3,4,6]) = [1, 1, 2, 3, 4, 4, 6]
  merge_sorted([1,1], [1,2,3]) = [1, 1, 1, 2, 3]
  merge_sorted([], [1,2]) = [1, 2]
```

**Static inspection:**

- Source articles and their metadata were read before revision.
- The canonical code and Lab JSON for `TP-000014` and `TP-000034` were extracted and compared against the source; both matched.
- Record IDs and module/order metadata were checked in the revised files.
- The five published files were checked through the GitHub Contents API; their decoded SHA-256 values matched the local files.
- `dsa_roadmap.html` and `publish/index.html` SHA-256 values were recomputed after the upload and remained unchanged.
- No application runtime, browser smoke test, or integration check was performed, because these articles are proposals and were not inserted into the app.

## 6. Files changed and deliberately untouched

**Added:**

- `editorial/stage10c/TP-000014.md`
- `editorial/stage10c/TP-000022.md`
- `editorial/stage10c/TP-000034.md`
- `editorial/stage10c/STAGE10C_REPORT.md`
- `editorial/stage10c/REVIEW_INSTRUCTION.md`

**Deliberately untouched:**

- the original 50 Topic Article files, including the three source articles;
- `dsa_roadmap.html` and `publish/index.html`;
- all canonical examples and Lab cases;
- the two visualizers and their contracts;
- curriculum identities, module/phase assignments, and relationships;
- the other 47 articles;
- Stage 10B editorial documents and the revised-draft snapshot.

## 7. Overall Project Roadmap Status

- **Application version:** `4.24.0`; no application or published output change.
- **Completed implementation baseline:** Stage 12 Interactive Algorithm Visualizer MVP; 50 authored articles, 38 examples, 229 Lab cases, 2 visualizers.
- **Current stage:** Stage 10C first editorial production trial. Three articles are revised and ready for independent review; none is integrated.
- **Not yet done:** review verdict and must-fix corrections; a decision on whether to accept the proposed teaching structures; integration mechanics; post-integration Lab/visualizer regression; any publish rebuild.
- **Next batch:** do not start another batch until this review gate is closed.

## 8. Review gate

This package is not “complete” because it follows a checklist. The review should decide whether the explanations actually teach the algorithms, whether the examples expose the relevant decisions, and whether the code and complexity claims survive independent checking. The review instruction is in `REVIEW_INSTRUCTION.md`.
