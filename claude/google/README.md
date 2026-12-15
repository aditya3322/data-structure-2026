# Google L6 (Staff) DSA Interview Prep

A focused question bank and plan for the coding rounds of a Google L6 (Staff Software Engineer) loop.

Problems marked ✅ already have a Java solution in this repo under [`src/main/java/neetcode`](../../src/main/java/neetcode).

---

## 1. What L6 coding rounds look like

- **Format:** usually 2 coding rounds (45 min each) alongside system design (often 2 rounds at L6) and Googleyness/leadership. Coding is typically in a shared doc or a simple editor, with no autocomplete and no running the code.
- **Level:** mostly LeetCode Medium, with Hard-leaning follow-ups. Problems are frequently Google-original, so pattern recognition matters more than memorized answers.
- **What separates L6 from L4/L5:**
  - Drive the problem yourself: clarify constraints, propose 2 approaches, pick one with reasoning, *then* code.
  - Clean, modular, production-quality code (good names, helper functions, edge cases handled) on the first pass.
  - Complexity analysis without being prompted, including space.
  - Handle the follow-up: "the input no longer fits in memory", "it's a stream", "make it concurrent", "it runs on 1,000 machines". Expect at least one scale/extension twist.
  - Self-test: walk through an example and an edge case before saying "done".
- **Signals graded:** Algorithms, Coding, Communication, Problem Solving. Leveling is decided mainly by design + leadership, but a weak coding signal can sink an L6 packet.

### The 45-minute plan

| Minutes | What to do |
|---|---|
| 0–5 | Restate, ask about input size, duplicates, negatives, empty input, expected output format |
| 5–10 | Brute force + complexity, then the optimal idea; get interviewer buy-in |
| 10–30 | Code it cleanly, talking as you go |
| 30–37 | Dry run on an example and edge cases, fix bugs |
| 37–45 | Follow-ups: scale, streaming, trade-offs |

---

## 2. Question bank by topic

Legend: 🟢 Easy · 🟡 Medium · 🔴 Hard · ⭐ frequently reported at Google

### 2.1 Arrays & Hashing

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) ✅ | 🟢 | Warm-up, hash map |
| 2 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) ✅ | 🟡 | Canonical key |
| 3 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) ✅ | 🟡 | Bucket sort vs heap |
| 4 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) ✅ | 🟡 | O(n) with a set |
| 5 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) ✅ | 🟡 | |
| 6 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | 🟡 | Prefix/suffix |
| 7 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) ⭐ | 🟡 | Prefix sum + map |
| 8 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) ⭐ | 🟡 | Design |
| 9 | [Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/) | 🟡 | |
| 10 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | 🔴 | In-place indexing |

### 2.2 Two Pointers

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [3Sum](https://leetcode.com/problems/3sum/) | 🟡 | Sort + two pointers |
| 2 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | 🟡 | |
| 3 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) ⭐ | 🔴 | Also stack version |
| 4 | [Next Permutation](https://leetcode.com/problems/next-permutation/) ⭐ | 🟡 | |
| 5 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | 🟡 | Dutch flag |

### 2.3 Sliding Window

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) ✅ | 🟢 | |
| 2 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) ✅ | 🟡 | |
| 3 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) ✅ | 🟡 | |
| 4 | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) ✅ | 🟡 | |
| 5 | [Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) ✅ | 🟡 | Rolling hash follow-up |
| 6 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) ✅ ⭐ | 🔴 | |
| 7 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) ✅ ⭐ | 🔴 | Monotonic deque |
| 8 | [Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) ⭐ | 🟡 | At most K distinct |
| 9 | [Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/) | 🔴 | atMost(K) − atMost(K−1) |

### 2.4 Stack & Monotonic Stack

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) ✅ | 🟢 | |
| 2 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) ✅ | 🟡 | |
| 3 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) ✅ | 🟡 | Monotonic stack |
| 4 | [Car Fleet](https://leetcode.com/problems/car-fleet/) ✅ | 🟡 | |
| 5 | [Decode String](https://leetcode.com/problems/decode-string/) ⭐ | 🟡 | |
| 6 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) ⭐ | 🔴 | |
| 7 | [Basic Calculator](https://leetcode.com/problems/basic-calculator/) | 🔴 | Parsing |
| 8 | [Min Stack](https://leetcode.com/problems/min-stack/) | 🟡 | Design |

### 2.5 Binary Search

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | 🟡 | |
| 2 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | 🟡 | |
| 3 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | 🟡 | Search on the answer |
| 4 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) ⭐ | 🟡 | Design + bisect |
| 5 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | 🔴 | Search on the answer |
| 6 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | 🔴 | |

### 2.6 Linked List

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | 🟢 | |
| 2 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | 🟡 | |
| 3 | [LRU Cache](https://leetcode.com/problems/lru-cache/) ⭐ | 🟡 | Must be fluent |
| 4 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) ⭐ | 🔴 | Heap; external-sort follow-up |
| 5 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | 🔴 | |
| 6 | [LFU Cache](https://leetcode.com/problems/lfu-cache/) | 🔴 | Design |

### 2.7 Trees

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | 🟡 | BFS template |
| 2 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | 🟡 | |
| 3 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) ⭐ | 🟡 | |
| 4 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) | 🟡 | |
| 5 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | 🟡 | Follow-up: frequent updates |
| 6 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | 🟡 | |
| 7 | [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) ⭐ | 🟡 | Tree → graph |
| 8 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) ⭐ | 🔴 | |
| 9 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) ⭐ | 🔴 | |
| 10 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | 🔴 | BIT / merge sort |

### 2.8 Tries

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | 🟡 | |
| 2 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | 🟡 | |
| 3 | [Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) ⭐ | 🟡 | Autocomplete |
| 4 | [Word Search II](https://leetcode.com/problems/word-search-ii/) ⭐ | 🔴 | Trie + backtracking |

### 2.9 Heap / Priority Queue

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | 🟡 | Quickselect vs heap |
| 2 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | 🟡 | |
| 3 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | 🟡 | |
| 4 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) ⭐ | 🔴 | Two heaps |
| 5 | [IPO](https://leetcode.com/problems/ipo/) | 🔴 | |
| 6 | [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem/) | 🔴 | Sweep + heap |

### 2.10 Intervals & Sweep Line

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) ⭐ | 🟡 | |
| 2 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | 🟡 | |
| 3 | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | 🟡 | Greedy |
| 4 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) ⭐ | 🟡 | |
| 5 | [My Calendar II](https://leetcode.com/problems/my-calendar-ii/) | 🟡 | TreeMap diff |
| 6 | [Range Module](https://leetcode.com/problems/range-module/) ⭐ | 🔴 | TreeMap design |

### 2.11 Graphs (BFS / DFS)

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) ⭐ | 🟡 | Follow-up: islands II |
| 2 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | 🟡 | |
| 3 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | 🟡 | Multi-source BFS |
| 4 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | 🟡 | |
| 5 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | 🟡 | |
| 6 | [Evaluate Division](https://leetcode.com/problems/evaluate-division/) ⭐ | 🟡 | Weighted graph |
| 7 | [Word Ladder](https://leetcode.com/problems/word-ladder/) ⭐ | 🔴 | Bidirectional BFS |
| 8 | [Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) ⭐ | 🔴 | BFS with state |
| 9 | [Bus Routes](https://leetcode.com/problems/bus-routes/) ⭐ | 🔴 | |

### 2.12 Topological Sort

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | 🟡 | Cycle detection |
| 2 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | 🟡 | Kahn's algorithm |
| 3 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) ⭐ | 🔴 | |
| 4 | [Parallel Courses III](https://leetcode.com/problems/parallel-courses-iii/) | 🔴 | Topo + DP |

### 2.13 Union-Find

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | 🟡 | |
| 2 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | 🟡 | |
| 3 | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) ⭐ | 🟡 | |
| 4 | [Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) ⭐ | 🟡 | |
| 5 | [Number of Islands II](https://leetcode.com/problems/number-of-islands-ii/) ⭐ | 🔴 | Online union-find |

### 2.14 Shortest Paths & MST

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | 🟡 | Dijkstra |
| 2 | [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) | 🟡 | Dijkstra on grid |
| 3 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) ⭐ | 🟡 | Bellman-Ford / BFS |
| 4 | [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | 🟡 | Prim / Kruskal |
| 5 | [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) | 🔴 | |
| 6 | [Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/) | 🔴 | Eulerian path |

### 2.15 Backtracking

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Subsets](https://leetcode.com/problems/subsets/) | 🟡 | |
| 2 | [Permutations](https://leetcode.com/problems/permutations/) | 🟡 | |
| 3 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | 🟡 | |
| 4 | [Word Search](https://leetcode.com/problems/word-search/) | 🟡 | |
| 5 | [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | 🟡 | |
| 6 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | 🟡 | |
| 7 | [N-Queens](https://leetcode.com/problems/n-queens/) | 🔴 | |
| 8 | [Expression Add Operators](https://leetcode.com/problems/expression-add-operators/) ⭐ | 🔴 | |

### 2.16 Dynamic Programming

**1-D**

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [House Robber](https://leetcode.com/problems/house-robber/) | 🟡 | |
| 2 | [Coin Change](https://leetcode.com/problems/coin-change/) | 🟡 | Unbounded knapsack |
| 3 | [Word Break](https://leetcode.com/problems/word-break/) ⭐ | 🟡 | |
| 4 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | 🟡 | |
| 5 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | 🟡 | O(n log n) version |
| 6 | [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | 🟡 | 0/1 knapsack |
| 7 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | 🟡 | |

**2-D / Strings**

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | 🟡 | |
| 2 | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | 🟡 | |
| 3 | [Edit Distance](https://leetcode.com/problems/edit-distance/) ⭐ | 🟡 | |
| 4 | [Maximal Square](https://leetcode.com/problems/maximal-square/) | 🟡 | |
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | 🟡 | Expand around center |
| 6 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) ⭐ | 🔴 | DFS + memo |
| 7 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | 🔴 | |
| 8 | [Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) | 🔴 | |

**Advanced (interval / bitmask / state machine)**

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | 🟡 | State machine |
| 2 | [Burst Balloons](https://leetcode.com/problems/burst-balloons/) | 🔴 | Interval DP |
| 3 | [Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) | 🔴 | Interval DP |
| 4 | [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | 🔴 | Bitmask BFS |
| 5 | [Number of Ways to Wear Different Hats to Each Other](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/) | 🔴 | Bitmask DP |

### 2.17 Greedy

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Jump Game](https://leetcode.com/problems/jump-game/) | 🟡 | |
| 2 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | 🟡 | |
| 3 | [Gas Station](https://leetcode.com/problems/gas-station/) | 🟡 | |
| 4 | [Hand of Straights](https://leetcode.com/problems/hand-of-straights/) | 🟡 | |
| 5 | [Candy](https://leetcode.com/problems/candy/) | 🔴 | Two passes |

### 2.18 Advanced Data Structures (L6 bonus)

| # | Problem | Diff | Notes |
|---|---|---|---|
| 1 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) | 🟡 | Fenwick / segment tree |
| 2 | [Snapshot Array](https://leetcode.com/problems/snapshot-array/) ⭐ | 🟡 | Versioned binary search |
| 3 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) | 🟡 | Follow-up: high QPS |
| 4 | [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) | 🟡 | TreeMap + map |
| 5 | [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) | 🔴 | |
| 6 | [Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/) | 🔴 | Geometry + GCD |

**Total: ~140 problems.** If time is short, do every ⭐ problem first, then every 🔴.

---

## 3. Patterns to master (templates to have at your fingertips)

- Prefix sums + hash map (count subarrays with property X)
- Variable sliding window with a "valid" condition; `atMost(K)` trick
- Monotonic stack / deque (next greater, window max, histogram)
- Binary search on the answer (min-max problems)
- BFS template with visited set; multi-source BFS; BFS with extra state `(r, c, k)`
- DFS with memoization (grid DP, longest path)
- Topological sort (Kahn's) and cycle detection
- Union-Find with path compression + union by rank
- Dijkstra with a min-heap; Bellman-Ford limited to K edges
- Two heaps (running median); heap of iterators (k-way merge)
- Trie insert/search + DFS over the trie
- Backtracking template: choose → recurse → un-choose
- DP: define state, transition, base case, iteration order, then space optimization
- TreeMap / ordered set for interval and "nearest key" problems (`floorKey`, `ceilingKey` in Java)

---

## 4. Common L6 follow-ups to practice out loud

For every medium you solve, answer at least one of these:

1. **Streaming:** the input arrives one element at a time. What state do you keep?
2. **Doesn't fit in memory:** external sort, chunking, k-way merge, sketches (Count-Min, HyperLogLog).
3. **Distributed:** shard the input across machines; what is the map step and the reduce step?
4. **Concurrency:** many threads call `add`/`get`. Where do you lock? Can it be lock-free?
5. **Frequent updates vs frequent queries:** which operation should be cheap? (e.g. BIT vs prefix array)
6. **Change one constraint:** negatives allowed, duplicates allowed, graph is directed, k is huge.

---

## 5. 10-week study plan

Plan for ~10–12 hours/week. Adjust if you are already strong in an area.

| Week | Focus | Target |
|---|---|---|
| 1 | Arrays & hashing, two pointers | 15 problems |
| 2 | Sliding window, stack / monotonic stack | 15 problems |
| 3 | Binary search, linked list, LRU/LFU design | 12 problems |
| 4 | Trees, tries | 15 problems |
| 5 | Heaps, intervals, sweep line | 12 problems |
| 6 | Graphs: BFS/DFS, topo sort, union-find | 18 problems |
| 7 | Shortest paths, MST, backtracking | 14 problems |
| 8 | DP 1-D and 2-D | 15 problems |
| 9 | Advanced DP, advanced data structures, greedy | 12 problems |
| 10 | Mock interviews + redo every ⭐ problem cold | 4–6 mocks |

**Every week:**
- Solve without an IDE at least half the time (Google Doc or plain editor).
- Time-box each problem to 35 minutes; if stuck, read the idea, then re-solve the next day from scratch.
- Do at least one mock per week from week 4 on (peer or paid platform).
- Keep a mistakes log: the bug, why it happened, the pattern you missed.

---

## 6. Day-of checklist

- [ ] Ask clarifying questions before writing any code
- [ ] State brute force and its complexity
- [ ] Get agreement on the optimal approach before coding
- [ ] Write helper functions with clear names
- [ ] Handle empty input, single element, duplicates, overflow
- [ ] Dry run one normal case and one edge case
- [ ] State final time and space complexity
- [ ] Discuss how the solution changes at scale

---

## 7. Resources

- [NeetCode 150](https://neetcode.io/practice) — the base set this repo already follows
- [LeetCode Google company tag](https://leetcode.com/company/google/) (Premium) — sort by "last 6 months"
- [Google's official interview prep page](https://www.google.com/about/careers/applications/interview-tips/)
- *Elements of Programming Interviews* (Java edition) — harder, Google-style problems
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) — behavioral and process guidance
