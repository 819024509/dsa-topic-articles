# DSA Topic Articles

50 source-faithful reading copies extracted from `dsa_roadmap.html` v4.24.0.

- **Source SHA-256:** `7BCFA64065AAF466075FD840C43D8EE4D37F5DB0BF4E987574DF433573441A29`
- **Articles:** 50
- **Sections:** 226
- **Canonical examples:** 38
- **Lab cases:** 229

These files preserve the source wording, section order, tables, code indentation, examples and Lab cases. Inline `<code>…</code>` was converted to Markdown inline code, and `&lt;`, `&gt;`, `&amp;` were decoded. The application source was not modified.

## Index

| # | Record ID | Title | Module |
| --- | --- | --- | --- |
| 1 | [TP-000001](articles/TP-000001.md) | Big-O / Big-Theta / Big-Omega；时间与空间复杂度 | M00 — Complexity Analysis & Correctness / 复杂度分析与正确性证明 |
| 2 | [TP-000004](articles/TP-000004.md) | Recursion Tree、Master Theorem | M00 — Complexity Analysis & Correctness / 复杂度分析与正确性证明 |
| 3 | [TP-000006](articles/TP-000006.md) | Loop Invariant、数学归纳法、算法正确性证明 | M00 — Complexity Analysis & Correctness / 复杂度分析与正确性证明 |
| 4 | [TP-000014](articles/TP-000014.md) | GCD / LCM；Euclidean 与 Extended Euclidean Algorithm | M02 — Mathematical Foundations / 算法所需数学基础 |
| 5 | [TP-000015](articles/TP-000015.md) | Binary Representation；AND / OR / XOR；Shift / Lowbit / Bit Mask | M02 — Mathematical Foundations / 算法所需数学基础 |
| 6 | [TP-000016](articles/TP-000016.md) | Modular Arithmetic、快速幂、Modular Inverse | M02 — Mathematical Foundations / 算法所需数学基础 |
| 7 | [TP-000022](articles/TP-000022.md) | Hash Table、Hash Function、Collision Resolution | M03 — Arrays, Strings & Hashing / 数组、字符串与哈希 |
| 8 | [TP-000026](articles/TP-000026.md) | Stack (LIFO)、Queue (FIFO)、Circular Queue、Deque | M04 — Stack, Queue & Deque / 栈、队列、双端队列与单调结构 |
| 9 | [TP-000027](articles/TP-000027.md) | Monotonic Increasing / Decreasing Stack | M04 — Stack, Queue & Deque / 栈、队列、双端队列与单调结构 |
| 10 | [TP-000028](articles/TP-000028.md) | Monotonic Deque / Queue | M04 — Stack, Queue & Deque / 栈、队列、双端队列与单调结构 |
| 11 | [TP-000031](articles/TP-000031.md) | Singly / Doubly / Circular Linked List | M05 — Linked List / 链表与指针操作 |
| 12 | [TP-000033](articles/TP-000033.md) | Fast / Slow Pointers | M05 — Linked List / 链表与指针操作 |
| 13 | [TP-000034](articles/TP-000034.md) | Reverse Linked List、Merge Sorted Lists | M05 — Linked List / 链表与指针操作 |
| 14 | [TP-000037](articles/TP-000037.md) | Merge Sort、Quick Sort、Heap Sort、Introsort | M06 — Sorting & Ordering / 排序、比较器与排序建模 |
| 15 | [TP-000044](articles/TP-000044.md) | Sorted Array + Two Pointers | M07 — Two Pointers / 双指针与原地变换 |
| 16 | [TP-000045](articles/TP-000045.md) | Fixed-size / Variable-size Window | M08 — Sliding Window / 滑动窗口 |
| 17 | [TP-000050](articles/TP-000050.md) | 1D / 2D Prefix Sum；Prefix XOR | M09 — Prefix Sum & Difference Array / 前缀和、差分与区间变换 |
| 18 | [TP-000055](articles/TP-000055.md) | Classic Binary Search；Lower Bound / Upper Bound | M10 — Binary Search & Answer Search / 二分查找与答案二分 |
| 19 | [TP-000057](articles/TP-000057.md) | Binary Search on Answer / Monotonic Predicate | M10 — Binary Search & Answer Search / 二分查找与答案二分 |
| 20 | [TP-000060](articles/TP-000060.md) | Greedy Choice Property、Optimal Substructure | M11 — Greedy & Interval Algorithms / 贪心、区间调度与扫描线 |
| 21 | [TP-000063](articles/TP-000063.md) | Sorting + Greedy；Heap + Greedy | M11 — Greedy & Interval Algorithms / 贪心、区间调度与扫描线 |
| 22 | [TP-000066](articles/TP-000066.md) | Recursion Semantics、Base Case、Recursion Tree | M12 — Recursion, Backtracking & Search / 递归、回溯与搜索剪枝 |
| 23 | [TP-000067](articles/TP-000067.md) | Divide and Conquer、DFS Search | M12 — Recursion, Backtracking & Search / 递归、回溯与搜索剪枝 |
| 24 | [TP-000068](articles/TP-000068.md) | Backtracking：Permutation / Combination / Subset | M12 — Recursion, Backtracking & Search / 递归、回溯与搜索剪枝 |
| 25 | [TP-000073](articles/TP-000073.md) | Preorder / Inorder / Postorder / Level-order | M13 — Tree Fundamentals & BST / 二叉树遍历与二叉搜索树 |
| 26 | [TP-000075](articles/TP-000075.md) | BST Search / Insert / Delete；Successor / Predecessor | M13 — Tree Fundamentals & BST / 二叉树遍历与二叉搜索树 |
| 27 | [TP-000077](articles/TP-000077.md) | Binary Heap；Min Heap / Max Heap | M14 — Heap & Priority Queue / 堆与优先队列 |
| 28 | [TP-000079](articles/TP-000079.md) | Top K、K-way Merge、Two Heaps | M14 — Heap & Priority Queue / 堆与优先队列 |
| 29 | [TP-000082](articles/TP-000082.md) | Trie Fundamentals；Insert / Search / Prefix Search | M15 — Trie & Prefix Structures / 字典树与前缀结构 |
| 30 | [TP-000087](articles/TP-000087.md) | Find / Union；Path Compression | M16 — Disjoint Set Union (DSU) / 并查集与可撤销并查集 |
| 31 | [TP-000093](articles/TP-000093.md) | Point Update / Prefix Query | M17 — Fenwick Tree / Binary Indexed Tree / 树状数组 |
| 32 | [TP-000098](articles/TP-000098.md) | Interval Decomposition；Point Update / Range Query | M18 — Segment Tree / 线段树与 Lazy Propagation |
| 33 | [TP-000102](articles/TP-000102.md) | Lazy Propagation：Range Add / Assign | M18 — Segment Tree / 线段树与 Lazy Propagation |
| 34 | [TP-000105](articles/TP-000105.md) | Sparse Table、Idempotent Operation | M19 — Static Range Query & Offline Query / Sparse Table、分块与 Mo 算法 |
| 35 | [TP-000114](articles/TP-000114.md) | DFS / BFS；Connected Components；Cycle Detection | M20 — Graph Representation & Traversal / 图建模、DFS、BFS 与拓扑排序 |
| 36 | [TP-000115](articles/TP-000115.md) | Grid Graph；Multi-source / Multi-state BFS | M20 — Graph Representation & Traversal / 图建模、DFS、BFS 与拓扑排序 |
| 37 | [TP-000116](articles/TP-000116.md) | Topological Sorting；Bipartite Graph | M20 — Graph Representation & Traversal / 图建模、DFS、BFS 与拓扑排序 |
| 38 | [TP-000117](articles/TP-000117.md) | BFS；0-1 BFS；Dijkstra | M21 — Shortest Path Algorithms / 最短路算法 |
| 39 | [TP-000118](articles/TP-000118.md) | Bellman-Ford；Negative Edge / Cycle | M21 — Shortest Path Algorithms / 最短路算法 |
| 40 | [TP-000122](articles/TP-000122.md) | Minimum Spanning Tree；Kruskal / Prim / Borůvka | M22 — Minimum Spanning Tree & Connectivity / 最小生成树与图连通结构 |
| 41 | [TP-000125](articles/TP-000125.md) | Strongly Connected Components | M22 — Minimum Spanning Tree & Connectivity / 最小生成树与图连通结构 |
| 42 | [TP-000133](articles/TP-000133.md) | State Definition、Transition、Base Case | M24 — DP Fundamentals & Basic DP / DP 基础、线性 DP 与网格 DP |
| 43 | [TP-000135](articles/TP-000135.md) | Linear DP、Grid DP、Path Counting | M24 — DP Fundamentals & Basic DP / DP 基础、线性 DP 与网格 DP |
| 44 | [TP-000138](articles/TP-000138.md) | 0/1 Knapsack；Complete Knapsack；Bounded Knapsack | M25 — Knapsack & Resource Allocation DP / 背包与资源分配 DP |
| 45 | [TP-000143](articles/TP-000143.md) | LIS；LCS；Longest Common Substring | M26 — Sequence DP & Interval DP / 序列 DP、LIS、LCS 与区间 DP |
| 46 | [TP-000145](articles/TP-000145.md) | Interval DP；Matrix Chain Multiplication | M26 — Sequence DP & Interval DP / 序列 DP、LIS、LCS 与区间 DP |
| 47 | [TP-000148](articles/TP-000148.md) | Tree DP：Subtree、Matching、Independent Set、Rerooting | M27 — Tree, Bitmask, Digit & Game DP / 树形、状态压缩、数位与博弈 DP |
| 48 | [TP-000160](articles/TP-000160.md) | Prefix Function、Failure Function、KMP | M29 — String Matching Fundamentals / KMP、Z Algorithm 与 Rolling Hash |
| 49 | [TP-000162](articles/TP-000162.md) | Rabin-Karp、Rolling / Polynomial Hash | M29 — String Matching Fundamentals / KMP、Z Algorithm 与 Rolling Hash |
| 50 | [TP-000176](articles/TP-000176.md) | Binary Lifting；Lowest Common Ancestor | M32 — LCA & Tree Queries / 最近公共祖先与树上查询 |
