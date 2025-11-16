# Mini-Algorithm Learning Framework
## Reimplementing labuladong's Algorithm Patterns From Scratch

> **Philosophy**: 刷题刷题，刷的是题，培养的是思维 (Practice problems to cultivate thinking)

---

## 🎯 Project Overview

This is a **reasoning-based, historically-grounded** learning project where we:
1. **Study** labuladong's algorithm articles deeply
2. **Understand** the historical evolution and reasoning behind each algorithm
3. **Reimplement** all data structures and algorithms from scratch (in C/C++)
4. **Document** every design decision with Architecture Decision Records (ADRs)
5. **Compare** our implementations with labuladong's explanations and standard library implementations
6. **Test** with LeetCode problems to validate understanding

---

## 📊 Repository Analysis

### What's in labuladong's Repository
- **Total Articles**: 86+ markdown files
- **Main Categories**: 5
  - Dynamic Programming (动态规划系列) - 18 articles
  - Data Structures (数据结构系列) - 16 articles
  - Algorithm Thinking (算法思维系列) - 17 articles
  - High-frequency Interviews (高频面试系列)
  - Multi-language Solutions (solution_code.md)

### What Our Mini Version Will Have
- **Target Size**: 15,000-25,000 lines of C/C++
- **Core Data Structures**: 12-15 (array, linked list, stack, queue, tree, heap, graph, hash table, trie, etc.)
- **Core Algorithms**: 30+ (sorting, searching, DP, backtracking, greedy, etc.)
- **Test Coverage**: 200+ LeetCode problems
- **Documentation**: 50+ ADRs + learning checkpoints

---

## 🏗️ Architecture Overview

```
Algorithm Problems
         ↓
   FRAMEWORK THINKING (Pattern Recognition)
         ↓
    ┌─────────────┬──────────────┬──────────────┐
    ▼             ▼              ▼              ▼
DATA STRUCTURES  TRAVERSAL    RECURSION    STATE MACHINE
(Implementation) (Iteration)  (Tree-based) (DP/Graph)
    │             │              │              │
    └─────────────┴──────────────┴──────────────┘
                   ↓
         PROBLEM-SPECIFIC LOGIC
                   ↓
              SOLUTION CODE
```

---

## 📁 Project Structure

```
mini-algo/
├── README.md                      # Project overview
├── LEARNING_GUIDE.md              # How to use this for learning
├── HISTORICAL_TIMELINE.md         # Algorithm evolution history
│
├── docs/
│   ├── adrs/                      # Architecture Decision Records
│   │   ├── 001-array-vs-linkedlist.md
│   │   ├── 002-recursion-vs-iteration.md
│   │   ├── 003-dp-memoization-strategy.md
│   │   └── ...
│   │
│   ├── comparisons/               # Our impl vs labuladong vs STL
│   │   ├── array-comparison.md
│   │   ├── tree-comparison.md
│   │   └── ...
│   │
│   ├── diagrams/                  # Visual explanations
│   │   ├── framework-thinking.svg
│   │   ├── backtracking-tree.svg
│   │   ├── dp-state-transition.svg
│   │   └── ...
│   │
│   ├── checkpoints/               # Learning milestones
│   │   ├── phase1-checkpoint.md   # Arrays & Linked Lists
│   │   ├── phase2-checkpoint.md   # Trees & Recursion
│   │   └── ...
│   │
│   └── references/                # Study materials
│       ├── labuladong-articles.md # Article index
│       ├── leetcode-mapping.md    # Problem references
│       ├── algorithm-history.md   # Historical context
│       └── papers.md              # Academic papers
│
├── src/
│   ├── foundations/               # Phase 1: Foundations
│   │   ├── array/
│   │   │   ├── dynamic_array.h
│   │   │   ├── dynamic_array.c
│   │   │   ├── two_pointers.c     # Pattern implementations
│   │   │   ├── sliding_window.c
│   │   │   └── binary_search.c
│   │   │
│   │   └── linkedlist/
│   │       ├── singly_linked.h
│   │       ├── singly_linked.c
│   │       ├── doubly_linked.h
│   │       ├── doubly_linked.c
│   │       └── cycle_detection.c
│   │
│   ├── linear_structures/         # Phase 2: Stacks & Queues
│   │   ├── stack/
│   │   ├── queue/
│   │   ├── deque/
│   │   └── monotonic_structures/
│   │
│   ├── trees/                     # Phase 3: Tree Algorithms
│   │   ├── binary_tree/
│   │   │   ├── traversal.c        # Pre/In/Post/Level order
│   │   │   ├── construction.c     # Build from traversals
│   │   │   └── path_problems.c
│   │   │
│   │   ├── bst/                   # Binary Search Tree
│   │   ├── avl/                   # AVL Tree
│   │   ├── rbtree/                # Red-Black Tree
│   │   └── trie/                  # Prefix Tree
│   │
│   ├── heaps/                     # Phase 4: Heap & Priority Queue
│   │   ├── binary_heap.c
│   │   └── heap_applications.c
│   │
│   ├── graphs/                    # Phase 5: Graph Algorithms
│   │   ├── graph_repr.c           # Adjacency list/matrix
│   │   ├── dfs_bfs.c
│   │   ├── union_find.c
│   │   ├── topological_sort.c
│   │   ├── dijkstra.c
│   │   └── minimum_spanning_tree.c
│   │
│   ├── dynamic_programming/       # Phase 6: DP Patterns
│   │   ├── fibonacci_variants.c
│   │   ├── knapsack.c
│   │   ├── subsequence.c
│   │   ├── stock_trading.c
│   │   └── game_theory.c
│   │
│   ├── backtracking/              # Phase 7: Backtracking
│   │   ├── permutations.c
│   │   ├── combinations.c
│   │   ├── subsets.c
│   │   ├── n_queens.c
│   │   └── sudoku.c
│   │
│   └── advanced/                  # Phase 8: Advanced Topics
│       ├── greedy/
│       ├── divide_conquer/
│       ├── bit_manipulation/
│       └── string_matching/
│
├── tests/
│   ├── unit/                      # Unit tests per module
│   ├── leetcode/                  # LeetCode problem solutions
│   │   ├── easy/
│   │   ├── medium/
│   │   └── hard/
│   ├── benchmarks/                # Performance comparisons
│   └── exercises/                 # Learning exercises
│
├── tools/
│   ├── visualizer/                # Algorithm visualizer
│   ├── debugger/                  # Step-through debugger
│   ├── profiler/                  # Performance analyzer
│   └── framework_extractor/       # Extract patterns from code
│
└── examples/
    ├── framework_templates/       # Reusable frameworks
    │   ├── tree_traversal.c
    │   ├── backtracking.c
    │   ├── dp_template.c
    │   └── sliding_window.c
    │
    └── problem_walkthroughs/      # Step-by-step solutions
        ├── 001_two_sum.md
        ├── 046_permutations.md
        └── ...
```

---

## 📅 Phased Implementation Timeline

### **Phase 1: Foundations - Arrays & Linked Lists** (Est. 8 commits, ~3000 lines, Week 1-2)

**Historical Context**: Arrays (1950s FORTRAN), Linked Lists (1950s Lisp)
**labuladong Articles**:
- 学习数据结构和算法的框架思维
- 双指针技巧

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 1.1 | Dynamic array implementation | ADR-001 | 数据结构基础 | - | 400 | Memory management, resizing |
| 1.2 | Two pointers pattern | ADR-002 | 双指针技巧 | LC 26, 27, 283 | 300 | Fast/slow pointers |
| 1.3 | Sliding window pattern | ADR-003 | 滑动窗口技巧进阶 | LC 3, 76, 438 | 400 | Window expansion/contraction |
| 1.4 | Binary search variations | ADR-004 | 二分查找详解 | LC 704, 34, 33 | 350 | Search space reduction |
| 1.5 | Singly linked list | ADR-005 | 链表基础 | LC 206, 92, 25 | 400 | Pointer manipulation |
| 1.6 | Doubly linked list | ADR-006 | 双向链表 | LC 146 (LRU) | 350 | Bidirectional traversal |
| 1.7 | Cycle detection | ADR-007 | 双指针-环检测 | LC 141, 142 | 250 | Floyd's algorithm |
| 1.8 | Merge & intersection | ADR-008 | 链表合并 | LC 21, 23, 160 | 300 | Multiple list handling |

**Checkpoint 1**: Implement LRU Cache from scratch (LC 146)

---

### **Phase 2: Linear Structures - Stack, Queue, Deque** (Est. 6 commits, ~2500 lines, Week 2-3)

**Historical Context**: Stack (1946), Queue (1960s OS), Deque (1970s)
**labuladong Articles**:
- 队列实现栈栈实现队列
- 单调栈
- 单调队列

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 2.1 | Stack (array-based) | ADR-009 | 栈的实现 | LC 20, 155 | 300 | LIFO principle |
| 2.2 | Queue (circular array) | ADR-010 | 队列实现 | LC 232, 622 | 350 | Circular buffer |
| 2.3 | Deque implementation | ADR-011 | 双端队列 | LC 641 | 300 | Double-ended ops |
| 2.4 | Monotonic stack | ADR-012 | 单调栈 | LC 496, 503, 739 | 450 | Next greater element |
| 2.5 | Monotonic queue | ADR-013 | 单调队列 | LC 239 | 400 | Sliding window max |
| 2.6 | Stack applications | ADR-014 | 栈的应用 | LC 150, 224, 227 | 700 | Expression evaluation |

**Checkpoint 2**: Implement calculator (LC 224) using stack

---

### **Phase 3: Trees - Binary Trees & BST** (Est. 10 commits, ~4500 lines, Week 3-5)

**Historical Context**: Binary Trees (1960s), BST (1960s), AVL (1962), Red-Black (1978)
**labuladong Articles**:
- 二叉树总结
- 二叉树系列1/2
- BST1/2

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 3.1 | Binary tree structure | ADR-015 | 二叉树基础 | - | 300 | Node definition |
| 3.2 | Recursive traversal | ADR-016 | 遍历框架 | LC 144, 94, 145 | 400 | Pre/In/Post order |
| 3.3 | Level-order traversal | ADR-017 | 层序遍历 | LC 102, 103, 107 | 350 | BFS on trees |
| 3.4 | Tree construction | ADR-018 | 构造二叉树 | LC 105, 106, 889 | 500 | Build from traversals |
| 3.5 | Path problems | ADR-019 | 路径问题 | LC 112, 113, 437 | 450 | DFS + backtracking |
| 3.6 | BST properties | ADR-020 | BST特性 | LC 98, 230, 538 | 400 | In-order → sorted |
| 3.7 | BST operations | ADR-021 | BST增删查 | LC 700, 701, 450 | 500 | Search/insert/delete |
| 3.8 | BST construction | ADR-022 | BST构造 | LC 108, 109 | 350 | Balanced BST |
| 3.9 | Lowest Common Ancestor | ADR-023 | LCA问题 | LC 236, 235 | 400 | Tree recursion |
| 3.10 | Serialize/Deserialize | ADR-024 | 序列化 | LC 297, 449 | 450 | Tree encoding |

**Checkpoint 3**: Solve 20 binary tree problems using framework thinking

---

### **Phase 4: Heaps & Priority Queues** (Est. 4 commits, ~2000 lines, Week 5-6)

**Historical Context**: Binary Heap (1964 Williams), Heap Sort (1964)
**labuladong Articles**:
- 二叉堆详解实现优先级队列

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 4.1 | Min/Max heap | ADR-025 | 二叉堆 | - | 600 | Heapify up/down |
| 4.2 | Priority queue | ADR-026 | 优先队列 | LC 215, 347 | 400 | Heap applications |
| 4.3 | Heap sort | ADR-027 | 堆排序 | - | 300 | In-place sorting |
| 4.4 | Advanced heap problems | ADR-028 | 堆的应用 | LC 23, 295, 373 | 700 | K-way merge, median |

**Checkpoint 4**: Implement median finder (LC 295) with two heaps

---

### **Phase 5: Graphs** (Est. 8 commits, ~3500 lines, Week 6-8)

**Historical Context**: Graph Theory (1736 Euler), DFS/BFS (1950s-60s), Dijkstra (1956), Union-Find (1964)
**labuladong Articles**:
- 图
- UnionFind算法详解
- 拓扑排序
- dijkstra算法

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 5.1 | Graph representations | ADR-029 | 图的表示 | - | 400 | Adj list/matrix |
| 5.2 | DFS traversal | ADR-030 | DFS框架 | LC 200, 695, 547 | 450 | Island problems |
| 5.3 | BFS traversal | ADR-031 | BFS框架 | LC 127, 433 | 400 | Shortest path |
| 5.4 | Union-Find | ADR-032 | 并查集 | LC 200, 547, 684 | 500 | Connected components |
| 5.5 | Topological sort | ADR-033 | 拓扑排序 | LC 207, 210 | 400 | DAG ordering |
| 5.6 | Dijkstra's algorithm | ADR-034 | 最短路径 | LC 743, 787 | 600 | Weighted graphs |
| 5.7 | Minimum spanning tree | ADR-035 | MST | - | 500 | Prim/Kruskal |
| 5.8 | Advanced graph problems | ADR-036 | 图的应用 | LC 765, 785 | 650 | Bipartite, coloring |

**Checkpoint 5**: Solve 10 graph problems using DFS/BFS/Union-Find

---

### **Phase 6: Dynamic Programming** (Est. 12 commits, ~5000 lines, Week 8-11)

**Historical Context**: DP (1950s Bellman), Memoization (1968)
**labuladong Articles**:
- 动态规划详解进阶
- 最长递增子序列
- 编辑距离
- 背包问题
- 团灭股票问题
- 子序列问题模板

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 6.1 | DP fundamentals | ADR-037 | DP框架 | LC 509, 70 | 300 | State transition |
| 6.2 | 1D DP problems | ADR-038 | 一维DP | LC 198, 213 | 400 | House robber |
| 6.3 | 2D DP problems | ADR-039 | 二维DP | LC 62, 64 | 400 | Path counting |
| 6.4 | Longest Increasing Subsequence | ADR-040 | LIS | LC 300, 354 | 450 | Binary search + DP |
| 6.5 | Longest Common Subsequence | ADR-041 | LCS | LC 1143, 583, 712 | 500 | 2D DP table |
| 6.6 | Edit distance | ADR-042 | 编辑距离 | LC 72, 115 | 450 | String DP |
| 6.7 | 0/1 Knapsack | ADR-043 | 背包 | LC 416, 494 | 500 | Subset sum |
| 6.8 | Complete knapsack | ADR-044 | 完全背包 | LC 322, 518 | 450 | Coin change |
| 6.9 | Stock trading | ADR-045 | 股票问题 | LC 121, 122, 123, 188, 714, 309 | 700 | State machine DP |
| 6.10 | Palindrome problems | ADR-046 | 回文DP | LC 5, 516, 647 | 500 | Interval DP |
| 6.11 | Game theory DP | ADR-047 | 博弈DP | LC 486, 877 | 450 | Minimax |
| 6.12 | Advanced DP | ADR-048 | DP优化 | LC 312, 1000 | 600 | Space/time optimization |

**Checkpoint 6**: Solve 30 DP problems across all categories

---

### **Phase 7: Backtracking** (Est. 7 commits, ~3000 lines, Week 11-13)

**Historical Context**: Backtracking (1960s), Constraint Satisfaction (1970s)
**labuladong Articles**:
- 回溯算法详解修订版
- BFS框架

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 7.1 | Backtracking framework | ADR-049 | 回溯框架 | - | 300 | Decision tree |
| 7.2 | Permutations | ADR-050 | 排列问题 | LC 46, 47 | 400 | Full permutation |
| 7.3 | Combinations | ADR-051 | 组合问题 | LC 77, 39, 40 | 450 | Pruning |
| 7.4 | Subsets | ADR-052 | 子集问题 | LC 78, 90 | 350 | Power set |
| 7.5 | N-Queens | ADR-053 | N皇后 | LC 51, 52 | 500 | Constraint checking |
| 7.6 | Sudoku solver | ADR-054 | 数独 | LC 37 | 550 | Complex constraints |
| 7.7 | Word search & paths | ADR-055 | 路径搜索 | LC 79, 212 | 650 | Grid backtracking |

**Checkpoint 7**: Solve all permutation/combination/subset problems

---

### **Phase 8: Advanced Algorithms** (Est. 8 commits, ~3500 lines, Week 13-15)

**Historical Context**: Greedy (1970s), Divide & Conquer (1960s), KMP (1977)
**labuladong Articles**:
- 贪心算法之区间调度问题
- 烧饼排序
- 常用的位操作
- 动态规划之KMP字符匹配算法

| Commit | Feature | ADR | labuladong Ref | LeetCode Problems | Lines | Learning Focus |
|--------|---------|-----|----------------|-------------------|-------|----------------|
| 8.1 | Greedy - Interval scheduling | ADR-056 | 区间调度 | LC 435, 452, 253 | 500 | Activity selection |
| 8.2 | Greedy - Huffman coding | ADR-057 | 贪心算法 | - | 400 | Optimal encoding |
| 8.3 | Divide & Conquer - Merge sort | ADR-058 | 归并排序 | LC 912, 315 | 450 | Divide & merge |
| 8.4 | Divide & Conquer - Quick sort | ADR-059 | 快速排序 | LC 215 | 400 | Partition |
| 8.5 | Bit manipulation | ADR-060 | 位运算 | LC 136, 137, 191, 231 | 400 | Bitwise tricks |
| 8.6 | String matching - KMP | ADR-061 | KMP算法 | LC 28 | 500 | Pattern matching |
| 8.7 | String matching - Rabin-Karp | ADR-062 | 字符串匹配 | LC 187, 214 | 450 | Rolling hash |
| 8.8 | Trie tree | ADR-063 | 前缀树 | LC 208, 211, 212 | 600 | Prefix queries |

**Checkpoint 8**: Implement all sorting algorithms + string matching

---

## 📝 ADR Template (Each Commit Includes One)

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted
**Date**: 2025-01-XX
**Commit**: [hash]
**labuladong Article**: [article name]
**LeetCode Problems**: LC XXX, XXX, XXX

---

## Context

What problem are we solving?
What are the constraints?
What did labuladong emphasize in the article?

---

## Decision

What approach did we choose?

### Code Example
```c
// Our mini-algo implementation
[code snippet]
```

---

## Rationale

### Why This Approach?
1. **Reason 1**: ...
2. **Reason 2**: ...

### labuladong's Framework
**Key insight from article**: "..."

**Framework pattern**:
```
[framework pseudocode from article]
```

### Alternatives Considered
- **Alternative A**: [why rejected]
- **Alternative B**: [why rejected]

---

## Comparison

### labuladong's Explanation
[Summary of article's key points]

### Our Implementation vs labuladong's Java Code
| Aspect | Our C impl | labuladong Java | Why Different? |
|--------|-----------|-----------------|----------------|
| ... | ... | ... | ... |

### Our Implementation vs STL/Standard Libraries
| Aspect | Our impl | C++ STL | Python | Java Collections |
|--------|----------|---------|--------|------------------|
| ... | ... | ... | ... | ... |

---

## Historical Evolution

**Original Algorithm**: [year, author]
**Key Milestones**:
- **1960s**: ...
- **1970s**: ...
- **Modern**: ...

**Why it matters**: Understanding history reveals the "why" behind design decisions.

---

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

### Time & Space Complexity
- **Time**: O(...)
- **Space**: O(...)
- **Can we do better?**: [analysis]

---

## Learning Outcomes

After this commit, you should understand:

1. **Concept 1**: ...
2. **Concept 2**: ...
3. **Concept 3**: ...

### Framework Thinking
What pattern can you extract and reuse?

```
[Reusable framework template]
```

---

## LeetCode Practice

Apply this to solve:
- **LC XXX**: [problem name] - [framework application]
- **LC XXX**: [problem name] - [framework application]

---

## References

- **labuladong Article**: [link]
- **LeetCode Problems**: [links]
- **Original Paper**: [if applicable]
- **Textbook**: [CLRS / Algorithms 4th ed / etc.]

---

## Exercises

### Exercise 1: Extend the Feature
**Task**: Modify the implementation to support [new feature]
**Difficulty**: ⭐⭐☆☆☆
**Estimated Time**: 30 minutes
**Learning Goal**: Understand [concept]

**Hints**:
- Consider how labuladong approached this in [article]
- You'll need to modify [files]

### Exercise 2: Debug the Code
**Task**: We've introduced a bug. Find and fix it.
**Difficulty**: ⭐⭐⭐☆☆
**Bug Description**: [what breaks]

### Exercise 3: Optimize
**Task**: Can you reduce the time/space complexity?
**Difficulty**: ⭐⭐⭐⭐☆
```

---

## 🎓 Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

**Completion Criteria**:
✅ All commits merged
✅ All unit tests pass
✅ All LeetCode problems solved
✅ Quiz score ≥ 80%

---

## Self-Assessment Quiz

### Conceptual Understanding

**1. Why did labuladong emphasize "framework thinking"?**
- **Answer**: [expected answer]
- **Reference**: 学习数据结构和算法的框架思维

**2. What is the core pattern for [algorithm]?**
- **Answer**: [framework code]

[More questions...]

---

## Hands-On Exercises

### Exercise 1: Framework Extraction
**Task**: Given this code, extract the reusable framework

```java
// labuladong's solution for LC XXX
[code]
```

**Expected output**: [framework template]

### Exercise 2: Pattern Application
**Task**: Apply the [pattern] framework to solve LC XXX (unseen problem)

**Success criteria**: Solve without looking at solution, using framework only

---

## Comparative Analysis

### Mini-Algo vs labuladong vs STL

| Aspect | Mini-Algo (C) | labuladong (Java) | C++ STL | Python | Why Different? |
|--------|---------------|-------------------|---------|--------|----------------|
| LOC | 500 | 50 | - | 10 | We build from scratch |
| Abstraction | Low-level | Mid-level | High | Very high | Learning focus |
| Features | Core only | Core + variants | Full-featured | Everything | Simplicity |

---

## Performance Benchmark

Run `make benchmark-phase-X`:

**Expectation**:
- Our impl should be within 2-3x of STL for correctness
- Focus is on understanding, not optimization (yet)

**Bottleneck Identification**:
- Where is our implementation slow?
- Why is STL faster?
- What optimization techniques do they use?

---

## LeetCode Problem Checklist

Solve these problems using ONLY the frameworks you've learned:

**Easy** (master these first):
- [ ] LC XXX - [name] - [pattern]
- [ ] LC XXX - [name] - [pattern]

**Medium** (main practice):
- [ ] LC XXX - [name] - [pattern]
- [ ] LC XXX - [name] - [pattern]

**Hard** (challenge):
- [ ] LC XXX - [name] - [pattern]

---

## Framework Mastery Check

Can you write the framework for [algorithm] from memory?

```
[Blank space for student to fill]
```

**Answer**:
```
[Correct framework]
```

---

## Reflection Questions

1. **What surprised you most about this phase?**
2. **Which problem was hardest? Why?**
3. **What pattern do you see across multiple problems?**
4. **How would you explain this to someone else?**
5. **What would you do differently next time?**

---

## Next Steps

Before moving to Phase X+1, ensure you can:

✅ Explain the core framework in [topic] to someone else
✅ Recognize when to apply [pattern] vs [alternative pattern]
✅ Implement [data structure] from scratch without reference
✅ Solve any [category] problem using the framework
✅ Identify time/space complexity by inspection

**If not, review**: [specific articles/commits]
```

---

## 🔧 Tools for Learning

### 1. Algorithm Visualizer
```bash
./tools/visualizer/show_algorithm array two_pointers LC26
# Shows step-by-step execution with visual representation
```

### 2. Framework Extractor
```bash
./tools/framework_extractor/extract.py solution.c
# Extracts the reusable pattern from your code
```

### 3. Interactive Debugger
```bash
./tools/debugger/step backtrack permutations
# Step through recursive calls, visualize decision tree
```

### 4. Performance Profiler
```bash
./tools/profiler/compare our_impl stl_impl python_impl
# Compare performance across implementations
```

### 5. LeetCode Integration
```bash
./tools/leetcode/submit LC46 src/backtracking/permutations.c
# Test against LeetCode test cases locally
```

---

## 📚 Additional Documentation

### HISTORICAL_TIMELINE.md
Maps each commit to algorithm history:

| Commit | Our Feature | Historical Context | Key Insight |
|--------|-------------|-------------------|-------------|
| 1.1 | Dynamic array | FORTRAN (1957) | First arrays in high-level language |
| 2.4 | Monotonic stack | Recent innovation | Pattern emerged from problem-solving |
| 5.6 | Dijkstra | Dijkstra (1956) | Greedy + priority queue |
| 6.6 | Edit distance | Wagner-Fischer (1974) | Classic DP application |

### REFERENCES.md
Links to all study materials:

**labuladong Articles**:
- [学习数据结构和算法的框架思维](link)
- [二叉树总结](link)
- [动态规划详解进阶](link)

**LeetCode Problem Index**:
- Arrays: LC 26, 27, 283, 1, 15, 18, ...
- Trees: LC 144, 94, 145, 102, 104, 110, ...
- DP: LC 70, 198, 213, 300, 72, 322, ...

**Historical Papers**:
- Dijkstra (1959): "A Note on Two Problems in Connexion with Graphs"
- Bellman (1954): "The theory of dynamic programming"
- Knuth-Morris-Pratt (1977): "Fast pattern matching in strings"

**Textbooks**:
- CLRS: Introduction to Algorithms (3rd ed)
- Sedgewick: Algorithms (4th ed)
- Kleinberg & Tardos: Algorithm Design

---

## 🎯 Commit Message Format

```
[Phase X.Y] Feature - Pattern/Framework

Brief description of implementation.

labuladong Article: [article name]
LeetCode Problems: LC XXX, XXX
Historical Context: [brief note]

Framework Pattern:
[pseudocode]

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Trade-offs:
- Simplified [X] because [Y]
- Optimized [A] by [B]

Learning Outcomes:
1. Understand [concept]
2. Master [pattern]
3. Apply to [problem types]

See docs/adrs/ADR-XXX.md for full decision record.
```

---

## ✅ What's Enhanced in This Approach?

| Enhancement | Benefit |
|-------------|---------|
| **Architecture Decision Records** | Understand *why*, not just *what* |
| **Historical Timeline** | See algorithm evolution and motivation |
| **Framework Thinking** | Extract reusable patterns from problems |
| **Learning Checkpoints** | Active learning with hands-on validation |
| **labuladong Comparison** | Connect our C impl to his Java explanations |
| **Multi-language Comparison** | See same pattern in C/C++/Java/Python |
| **LeetCode Integration** | Validate learning with real problems |
| **Interactive Tools** | Visualize execution, don't just read |
| **Pattern Recognition** | Train to see frameworks in problems |

---

## 🚀 Getting Started

### First Commit: Project Setup + Dynamic Array

Will include:
✅ Project structure
✅ ADR-001: Array vs Linked List storage
✅ Comparison with labuladong's 数据结构基础
✅ Historical note: FORTRAN arrays
✅ Working dynamic array (400 lines C)
✅ Unit tests
✅ README with framework thinking guide

**Estimated time**: 3-4 hours of work, but foundation for all future learning

---

## 📖 Learning Philosophy

### labuladong's Core Insights

1. **"框架思维" (Framework Thinking)**
   - Don't memorize solutions
   - Extract reusable patterns
   - Apply frameworks to new problems

2. **"数据结构存储只有两种:数组和链表" (Only two storage methods)**
   - Everything else is abstraction on top
   - Understand the fundamentals deeply

3. **"遍历方式无非迭代和递归" (Only two traversal methods)**
   - Linear: iteration
   - Non-linear: recursion
   - All algorithms use one or both

4. **"所有递归算法,本质上都是树的遍历问题" (All recursion is tree traversal)**
   - DP = traversing decision tree
   - Backtracking = DFS on decision tree
   - Divide & Conquer = tree structure

### Our Implementation Philosophy

1. **Build from Scratch**
   - No library dependencies (except stdlib for basic I/O)
   - Understand every line of code
   - Control over all design decisions

2. **Document Every Decision**
   - ADRs force deep thinking
   - Compare multiple approaches
   - Explain trade-offs

3. **Test Extensively**
   - Unit tests for each function
   - LeetCode problems for validation
   - Performance benchmarks for understanding

4. **Learn by Doing**
   - Reading is not enough
   - Implementing solidifies understanding
   - Teaching (documentation) deepens mastery

---

## 🎓 Success Metrics

You've successfully completed this learning journey when you can:

✅ **Implement** any basic data structure from scratch without reference
✅ **Recognize** which framework applies to a new problem
✅ **Extract** the pattern from labuladong's Java code
✅ **Apply** the framework to solve unseen LeetCode problems
✅ **Explain** the "why" behind algorithm design decisions
✅ **Compare** trade-offs between different approaches
✅ **Optimize** by understanding time/space complexity deeply
✅ **Teach** these concepts to others clearly

---

## 📞 Ready to Start?

**Proposed First 3 Commits**:
1. Project setup + Dynamic array + ADR-001
2. Two pointers pattern + ADR-002 + LC 26, 27, 283
3. Sliding window pattern + ADR-003 + LC 3, 76

**Estimated Timeline**: 15 weeks for all 8 phases (60+ commits, 25,000+ lines of code)

**Expected Outcome**: Deep understanding of algorithms through framework thinking, historical context, and hands-on implementation.

---

**Let's build mini-algo and master algorithmic thinking! 🚀**
