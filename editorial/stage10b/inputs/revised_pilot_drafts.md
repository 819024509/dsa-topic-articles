Revised editorial drafts — first pilot
I have prepared revised versions below. These are editorial proposals, not changes to your GitHub repository or application source.

The revisions retain the four original Topic identities and their intended scope, but improve the sequence of explanations and add more useful examples.

# TP-000001 — Big-O, Big-Theta, Big-Omega: Time and Space Complexity

**Summary**

Complexity analysis describes how an algorithm's resource usage grows as its input grows. It helps us understand scalability without depending on a particular computer, programming language, or execution time.

## 1. Start with the input, then count the work

Before analyzing an algorithm, identify what makes the input larger.

- An array or string usually uses \(n\), its length.
- A graph uses \(V\), the number of vertices, and \(E\), the number of edges.
- A matrix may use \(r\) rows and \(c\) columns.

Then ask: if the input becomes larger, how much more work does the algorithm perform?

Consider:

```python
def find_max(nums):
    best = nums[0]
    for x in nums:
        if x > best:
            best = x
    return best
```

If the list contains \(n\) elements, the loop examines each element once. The number of comparisons grows proportionally to \(n\), so the time complexity is \(\Theta(n)\).

The important idea is not that the loop runs exactly \(n\) machine instructions. It is that its work grows linearly with the input size.

## 2. Understand the three growth bounds

Let \(T(n)\) describe an algorithm's running time for inputs of size \(n\).

| Notation | Meaning | Intuition |
|---|---|---|
| \(O(f(n))\) | Asymptotic upper bound | The cost does not grow faster than this rate, up to a constant factor |
| \(\Omega(f(n))\) | Asymptotic lower bound | The cost grows at least this quickly, up to a constant factor |
| \(\Theta(f(n))\) | Asymptotically tight bound | Both an upper and a lower bound hold |

For example, if \(T(n)=3n^2+5n+2\), then \(T(n)=\Theta(n^2)\). The quadratic term eventually dominates the lower-order terms.

Big-O is not synonymous with worst-case complexity. These are different questions:

- Best, average, and worst case describe which inputs or scenarios are being analyzed.
- Big-O, Big-Omega, and Big-Theta describe the mathematical bound on the resulting cost function.

A worst-case running time can be \(O(n^2)\), while its tight bound may be \(\Theta(n^2)\).

## 3. Recognize common growth patterns

| Code pattern | Typical time complexity | Reason |
|---|---|---|
| One loop over \(n\) elements | \(\Theta(n)\) | Each element is processed once |
| Two sequential loops over the same \(n\) elements | \(\Theta(n)\) | Their costs add |
| Two nested loops, each running \(n\) times | \(\Theta(n^2)\) | There are \(n \times n\) iterations |
| Repeatedly halve the remaining search range | \(\Theta(\log n)\) | The input size shrinks geometrically |
| Sort using a comparison-based \(O(n\log n)\) algorithm | \(O(n\log n)\) | The algorithm performs work across logarithmically many levels |

Be careful: these are patterns, not automatic rules. Two sequential loops over independently sized inputs may cost \(O(n+m)\). A nested loop may also have a triangular or otherwise non-constant number of inner iterations.

## 4. A practical method for analyzing code

1. Identify every independent input dimension.
2. Count how many times each loop or major operation executes.
3. Combine sequential work by addition.
4. Combine nested work by summing the actual inner-loop cost across outer iterations.
5. For recursive functions, write a recurrence and analyze it separately.
6. Simplify the result by removing constant factors and lower-order terms when giving an asymptotic bound.

For space complexity, identify the additional memory the algorithm creates:

- A few variables usually contribute \(O(1)\).
- A list containing \(n\) elements contributes \(O(n)\).
- A recursion stack may contribute \(O(h)\), where \(h\) is the maximum recursion depth.

State whether you are counting auxiliary space or total space. Auxiliary space excludes the input itself; total space includes it.

## 5. Important qualifications

- \(O(2n)\) and \(O(n)\) describe the same asymptotic growth, but constants can still matter in real implementations.
- An \(O(n)\) algorithm can outperform an \(O(\log n)\) algorithm on small inputs if its constant factors are much smaller. Asymptotically, the logarithmic function eventually grows more slowly.
- A hash table usually offers expected \(O(1)\) lookup, not an unconditional worst-case guarantee.
- An algorithm's time and space complexities must be analyzed separately. A recursive algorithm may have a small call stack but allocate substantial additional memory.

The purpose of complexity analysis is to understand how your own code scales, not merely to memorize a ranking of common complexity classes.

---

# TP-000004 — Recursion Trees and the Master Theorem

**Summary**

A recurrence describes the running cost of a recursive algorithm. A recursion tree explains where that cost comes from; the Master Theorem provides a shortcut for a specific family of divide-and-conquer recurrences.

## 1. Turn recursive code into a cost equation

Consider merge sort.

It divides an input into two halves, sorts each half recursively, and merges the two sorted results in linear time.

Its running time can be represented as:

\[
T(n)=2T(n/2)+\Theta(n)
\]

Each part has a direct meaning:

- \(2T(n/2)\): two recursive calls, each working on half the input.
- \(\Theta(n)\): the work required to merge the two halves.

A recurrence is therefore not just a mathematical formula. It is a compact description of the recursive structure of the code.

## 2. Build a recursion tree to understand the cost

For merge sort, examine the work at each level.

| Level | Number of subproblems | Size of each | Total work at that level |
|---|---:|---:|---:|
| 0 | 1 | \(n\) | \(\Theta(n)\) |
| 1 | 2 | \(n/2\) | \(\Theta(n)\) |
| 2 | 4 | \(n/4\) | \(\Theta(n)\) |
| \(d\) | \(2^d\) | \(n/2^d\) | \(\Theta(n)\) |

Why does every level cost \(\Theta(n)\)?

At level \(d\), there are \(2^d\) subproblems. Each performs work proportional to \(n/2^d\).

Multiplying them gives:

\[
2^d \cdot \frac{n}{2^d}=n
\]

The input size is halved at every level, so the tree has approximately \(\log_2 n\) levels.

Every level contributes linear work. Therefore:

\[
T(n)=\Theta(n\log n)
\]

This is the central intuition behind recursion-tree analysis: count the total work at each depth, then add the contributions of all levels.

## 3. Identify the three Master Theorem parameters

For a recurrence of the form

\[
T(n)=aT(n/b)+f(n)
\]

identify:

| Parameter | Meaning |
|---|---|
| \(a\) | Number of recursive subproblems |
| \(b\) | Factor by which each subproblem shrinks |
| \(f(n)\) | Work performed outside the recursive calls |

The recursive structure contributes the benchmark:

\[
n^{\log_b a}
\]

This represents the growth associated with the number of leaves in a balanced recursion tree with constant-size base cases.

The Master Theorem compares the non-recursive work \(f(n)\) with this benchmark.

## 4. Apply the three cases

Let \(p=\log_b a\). Under the standard Master Theorem assumptions:

| Comparison | Result | Intuition |
|---|---|---|
| \(f(n)=O(n^{p-\epsilon})\) for some \(\epsilon>0\) | \(\Theta(n^p)\) | The leaves dominate |
| \(f(n)=\Theta(n^p)\) | \(\Theta(n^p\log n)\) | Each level contributes comparable work |
| \(f(n)=\Omega(n^{p+\epsilon})\), with the regularity condition \(a f(n/b)\le c f(n)\) for some \(c<1\) | \(\Theta(f(n))\) | The work near the root dominates |

For merge sort:

- \(a=2\)
- \(b=2\)
- \(f(n)=\Theta(n)\)
- \(n^{\log_2 2}=n\)

This is the second case, so the result is \(\Theta(n\log n)\).

For binary search:

\[
T(n)=T(n/2)+\Theta(1)
\]

There is one recursive subproblem, so \(a=1\), \(b=2\), and \(n^{\log_2 1}=1\). The non-recursive work is constant, so the result is \(\Theta(\log n)\).

## 5. Know when the shortcut does not apply

The standard Master Theorem is designed for recurrences with equal-sized subproblems and a particular polynomial comparison.

Examples outside its standard form include:

- Uneven splits: \(T(n)=T(n/3)+T(2n/3)+\Theta(n)\).
- Subtract-and-conquer: \(T(n)=T(n-1)+\Theta(1)\).
- Recurrences with irregular or non-polynomial work that do not satisfy the theorem's cases.

For these, use a recursion tree, substitution, or a more general method such as the Akra–Bazzi theorem when appropriate.

Also remember that time and space are separate analyses. Merge sort takes \(\Theta(n\log n)\) time and typically \(\Theta(n)\) auxiliary space, even though its recursion depth is only \(\Theta(\log n)\).

Always derive the recurrence from the actual recursive code before applying a theorem. A correct theorem applied to an incorrect recurrence still produces an incorrect answer.

---

# TP-000055 — Classic Binary Search, Lower Bound, and Upper Bound

**Summary**

Binary search works by maintaining a range in which the answer must still exist. The exact invariant determines whether we are finding an arbitrary match, the first value not smaller than a target, or the first value strictly greater than it.

## 1. The key requirement: sorted data

Binary search relies on order.

If the sequence is sorted in ascending order, comparing a middle element with the target tells us which part of the sequence can be discarded.

For example:

```text
[1, 3, 3, 5, 8, 8, 12]
```

If the target is 5 and the middle value is 8, every value at or after that middle position is too large. We can discard that portion when searching for the target.

The key is not simply choosing a midpoint. It is proving that the discarded range cannot contain the answer.

## 2. Three different search goals

| Operation | What it finds | Predicate boundary |
|---|---|---|
| Classic binary search | An index containing the target, if one exists | Equality |
| Lower bound | First index with `nums[i] >= target` | First true for `nums[i] >= target` |
| Upper bound | First index with `nums[i] > target` | First true for `nums[i] > target` |

Lower and upper bounds return insertion positions. These positions may equal `len(nums)` when no qualifying element exists.

For duplicates, lower bound returns the first equal element, while upper bound returns the position immediately after the last equal element.

## 3. Understand the shared boundary-search invariant

Both lower bound and upper bound can use the half-open interval `[lo, hi)`.

For lower bound:

- Every index before `lo` has a value smaller than the target.
- Every index at or after `hi` has a value greater than or equal to the target.
- The first qualifying position must therefore be within `[lo, hi)` or at its final boundary.

For upper bound, replace the comparison:

- Every index before `lo` has a value less than or equal to the target.
- Every index at or after `hi` has a value strictly greater than the target.

The algorithm repeatedly shrinks the uncertain interval until `lo == hi`.

## 4. Implement lower bound and upper bound

```python
def lower_bound(nums, target):
    lo, hi = 0, len(nums)

    while lo < hi:
        mid = (lo + hi) // 2

        if nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid

    return lo


def upper_bound(nums, target):
    lo, hi = 0, len(nums)

    while lo < hi:
        mid = (lo + hi) // 2

        if nums[mid] <= target:
            lo = mid + 1
        else:
            hi = mid

    return lo
```

The only logical difference is the comparison:

- Lower bound moves right when `nums[mid] < target`.
- Upper bound moves right when `nums[mid] <= target`.

That single change shifts the boundary from the first value greater than or equal to the target to the first value strictly greater than it.

## 5. Work through an example

For:

```text
nums = [1, 3, 3, 5, 8, 8, 12]
target = 3
```

| Result | Index | Explanation |
|---|---:|---|
| Lower bound | 1 | First value greater than or equal to 3 |
| Upper bound | 3 | First value strictly greater than 3 |
| Equal range | `[1, 3)` | The two occurrences of 3 |
| Classic search | Any of 1 or 2 | Either index contains 3 |

The interval `[lower_bound, upper_bound)` identifies every occurrence of the target. Its length gives the number of occurrences.

## 6. Classic equality search

A simple way to implement classic search while reusing the lower-bound logic is:

```python
def binary_search(nums, target):
    i = lower_bound(nums, target)

    if i < len(nums) and nums[i] == target:
        return i

    return -1
```

This version returns the first occurrence when duplicates exist. A conventional midpoint equality search may return any matching occurrence instead.

These are different contracts. Always know which one the problem requires.

## 7. Common mistakes

- Mixing inclusive and exclusive interval conventions.
- Moving `hi` to `mid - 1` in lower bound and accidentally skipping a possible first answer.
- Using `<` instead of `<=` when implementing upper bound.
- Returning `-1` for a missing lower or upper bound instead of the insertion position.
- Applying binary search to data that is not sorted under the comparison being used.

Both boundary searches take \(O(\log n)\) time and \(O(1)\) auxiliary space. The sequence must be sorted.

---

# TP-000114 — DFS, BFS, Connected Components, and Cycle Detection

**Summary**

DFS and BFS explore graphs by maintaining a frontier of discovered but unprocessed vertices. DFS explores deeply before backtracking; BFS explores one distance layer at a time. Both can traverse an adjacency-list graph in \(O(V+E)\) time.

## 1. Represent the graph

An adjacency list stores the neighbors of each vertex.

For example:

```text
A: B, C
B: A, D
C: A, D
D: B, C
```

This represents an undirected graph. Each edge appears in both endpoints' neighbor lists.

Common representations:

| Representation | Space | Useful when |
|---|---|---|
| Adjacency list | \(O(V+E)\) | Traversing sparse or general graphs |
| Adjacency matrix | \(O(V^2)\) | Frequent edge-existence queries on dense graphs |
| Edge list | \(O(E)\) | Processing all edges directly |

The representation affects traversal cost. With adjacency lists, each vertex's neighbors can be examined efficiently.

## 2. Understand the frontier

A traversal needs two things:

- A frontier containing discovered vertices that have not yet been processed.
- A visited set recording vertices that have already been discovered.

The frontier determines the traversal order.

| Property | DFS | BFS |
|---|---|---|
| Frontier | Stack or recursion | Queue |
| Exploration | Goes deep, then backtracks | Processes one layer at a time |
| Shortest path in an unweighted graph | Not guaranteed | Guaranteed |
| Typical uses | Components, cycle detection, topological ordering | Unweighted shortest paths, levels, minimum number of edges |

Both have \(O(V+E)\) time complexity when traversing the entire graph using adjacency lists.

## 3. See why BFS explores by distance

Consider:

```text
A -- B -- D
|    |
C -- E
```

Starting at A, BFS first discovers A's immediate neighbors. Only after processing the current layer does it explore vertices farther away.

The queue might evolve as:

```text
Start:       [A]
Process A:   [B, C]
Process B:   [C, D, E]
Process C:   [D, E]
```

The exact order depends on adjacency-list order, but every vertex at distance 1 is discovered before vertices at distance 2.

This is why BFS finds shortest paths in an unweighted graph: every edge contributes one step, and the queue processes vertices in nondecreasing distance from the starting vertex.

## 4. Mark vertices when they are discovered

This rule is essential:

**Mark a vertex visited when you enqueue or push it, not when you later remove it from the frontier.**

Suppose two already discovered vertices both connect to the same unseen neighbor. If we delay marking that neighbor, both vertices may add it to the queue or stack.

Marking on discovery prevents duplicate frontier entries and ensures each vertex is processed once.

## 5. Count connected components with DFS

A connected component is a maximal group of vertices in which every pair is connected by some path.

To count components:

1. Mark every vertex initially unseen.
2. Scan all vertices.
3. When an unseen vertex is found, start a DFS from it and increment the component count.
4. Mark vertices when they are discovered.
5. Continue until that DFS finishes, then resume scanning.

Every DFS discovers exactly the vertices in one component. Each component is therefore counted once.

An isolated vertex is also a component, even though it has no edges.

## 6. Detect cycles carefully

For an undirected simple graph, DFS can detect a cycle by encountering an already visited neighbor that is not the current vertex's parent.

The parent exception matters because an undirected edge appears in both directions. Returning along the edge just used to enter the current vertex is not a cycle.

For directed graphs, the rule is different. A visited neighbor may have been fully processed earlier and does not necessarily imply a cycle. A standard DFS uses three states:

- Unvisited: never discovered.
- Visiting: currently on the DFS path.
- Finished: all outgoing edges have been processed.

An edge to a Visiting vertex indicates a directed cycle.

For multigraphs with parallel edges, parent-edge identity may be needed rather than simply comparing parent vertices.

## 7. Complexity and practical boundaries

For a complete traversal of an adjacency-list graph:

- Time: \(O(V+E)\).
- Visited structure: \(O(V)\).
- BFS frontier: up to \(O(V)\) in the worst case.
- Iterative DFS stack: up to \(O(V)\) in the worst case.
- Recursive DFS call stack: \(O(h)\), where \(h\) is the maximum DFS depth, up to \(O(V)\).

If traversing only the component reachable from a starting vertex, the traversal cost is \(O(V_r+E_r)\), where \(V_r\) and \(E_r\) are the vertices and edges reached.

BFS is appropriate for shortest paths when all edges have equal cost. For weighted edges, ordinary BFS no longer guarantees the minimum total cost; algorithms such as Dijkstra's are needed for nonnegative weights.