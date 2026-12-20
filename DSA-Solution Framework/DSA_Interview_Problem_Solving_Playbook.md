# DSA Interview Problem-Solving Playbook

*A practical guide to recognizing problem structures, choosing data
structures and algorithms, deriving solutions, implementing them in
Python, and improving through deliberate practice.*

## 1. The Goal

Strong DSA performance is not just knowing algorithms or memorizing
solutions. It is the ability to:

1.  Understand an unfamiliar problem precisely.
2.  Extract constraints and identify what they imply.
3.  Develop a straightforward baseline solution.
4.  Find the bottleneck in that solution.
5.  Recognize a useful data structure or algorithmic pattern.
6.  Design an algorithm and state the invariant that makes it correct.
7.  Implement it clearly in Python.
8.  Test edge cases and analyze complexity.
9.  Explain the reasoning and learn from the attempt.

The goal is to make this process habitual. A pattern is a tool to derive
and justify, not a label to guess from a keyword.

## 2. End-to-End Problem-Solving Framework

### Step 1 --- Understand the problem

Restate the problem in your own words. Identify the input, required
output, duplicates, ordering assumptions, valid ranges, and whether the
problem concerns a contiguous range, subsequence, subset, or arbitrary
combination.

Do not code while the required behavior is still ambiguous.

### Step 2 --- Work through examples

Create a typical case, the smallest valid case, and cases involving
duplicates, negative values, empty input (if allowed), no solution, or
boundary values. Trace the expected output manually.

### Step 3 --- Inspect constraints

Constraints help determine feasible complexity.

  Approximate input scale   Commonly feasible approaches
  ------------------------- ------------------------------------------------
  Around 10                 Exhaustive search, subsets, permutations
  Around 20--25             Exponential search with pruning or bitmasks
  Around 100                Some cubic or quadratic approaches
  Around 1,000              Often quadratic
  Around 100,000            Usually O(n log n) or O(n)
  Around 1,000,000          Usually O(n) or carefully optimized O(n log n)

These are heuristics, not guarantees. Runtime limits, test-case count,
memory, and constant factors matter.

Ask whether the input is sorted, whether values have a small range,
whether data changes between queries, and whether memory is constrained.

### Step 4 --- Derive brute force

Start with the simplest correct approach. State its time and space
complexity. A brute-force solution gives a correctness baseline and can
expose repeated work.

### Step 5 --- Find the bottleneck

Ask:

-   Am I repeatedly searching for the same information?
-   Am I recalculating the same sum?
-   Am I examining pairs or ranges unnecessarily?
-   Would sorting reveal useful order?
-   Can I maintain information as I scan?
-   Are subproblems repeated?
-   Is there a next-greater/smaller relationship?
-   Is this naturally a tree, graph, or grid traversal?

Optimize a specific bottleneck rather than randomly trying patterns.

### Step 6 --- Generate pattern hypotheses

Form one or two plausible approaches. For each, explain what work it
removes, what state it maintains, what invariant it preserves, and what
assumptions it requires.

### Step 7 --- Design before coding

Write down the chosen data structures, algorithm steps, maintained
state, invariant, boundary handling, and correctness reasoning.

### Step 8 --- Implement in Python

Prefer clear names and straightforward control flow. Use built-in
structures appropriately, avoid unnecessary cleverness, and be explicit
about boundaries and mutation.

### Step 9 --- Test deliberately

Test normal cases, minimum-size input, empty input if valid, duplicates,
negative and zero values, sorted and reverse-sorted data, no-solution
cases, multiple-solution cases, and boundary indices.

### Step 10 --- Analyze and explain

Explain why the algorithm is correct, its time and auxiliary-space
complexity, assumptions, and trade-offs against brute force. Distinguish
expected, average, and worst-case complexity where relevant.

## 3. Complexity Reference

  Complexity   Typical examples
  ------------ -----------------------------------------------------
  O(1)         Array index access, stack top access
  O(log n)     Binary search, heap insertion/removal
  O(n)         Single traversal, linear search, frequency counting
  O(n log n)   Efficient comparison sorting
  O(n²)        All pairs, nested comparisons
  O(n³)        All triples
  O(2ⁿ)        Enumerating subsets
  O(n!)        Enumerating permutations

A nested loop is not automatically O(n²): inspect the actual iteration
ranges and whether work is amortized.

## 4. DSA Pattern Recognition Guide

Patterns are reusable solution structures. Problem wording can provide
clues, but the underlying structure matters more than keywords.

### Arrays and strings

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  Two pointers            Sorted data, pairs,     Move two indices
                          inward/outward scan,    according to a
                          partitioning            condition

  Sliding window          Contiguous subarray or  Maintain information
                          substring               for a moving interval

  Prefix sum              Repeated range sums or  Precompute cumulative
                          subarray totals         information

  Prefix sum + HashMap    Count/find subarrays    Store earlier
                          with a target           prefix-sum frequencies
                                                  or indices

  Hashing/frequency       Duplicates, counts,     Trade space for fast
                          membership, anagrams    lookup

  Difference array        Many range updates      Represent changes at
                                                  boundaries

  Binary search           Sorted data or          Repeatedly eliminate
                          monotonic feasibility   half the search space
  -----------------------------------------------------------------------

### Sorting and ordering

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  Sorting + greedy        Choices become easier   Sort, then make
                          after ordering          justified choices

  Sorting + two pointers  Pair or triplet         Exploit order to move
                          conditions              pointers

  Intervals               Overlap, merging,       Sort by boundaries and
                          scheduling              process relationships

  Sweep line              Events over a           Process sorted boundary
                          coordinate or timeline  events

  Heap / priority queue   Repeatedly need         Maintain the next
                          smallest/largest item   priority item

  Quickselect             Need kth                Partition around a
                          smallest/largest, not   pivot
                          full order              
  -----------------------------------------------------------------------

### Stacks and queues

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  Stack                   Nested structure, undo, Process the most recent
                          matching, parsing       unresolved item

  Monotonic stack         Next greater/smaller,   Maintain ordered
                          histogram boundaries    unresolved candidates

  Queue                   First-in-first-out      Process in arrival
                          processing              order

  BFS                     Shortest number of      Explore by increasing
                          edges in an unweighted  distance
                          graph; level order      

  Monotonic deque         Sliding-window          Maintain useful
                          minimum/maximum         candidates in order
  -----------------------------------------------------------------------

### Recursion and search

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  Backtracking            Generate combinations,  Choose, recurse, undo
                          arrangements, paths     

  Pruning                 Branches cannot succeed Stop exploring
                                                  impossible branches

  Divide and conquer      Independent subproblems Solve parts and combine

  Branch and bound        Optimization search     Avoid branches that
                                                  cannot improve the best
                                                  result
  -----------------------------------------------------------------------

### Dynamic programming

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  Memoization             Recursive subproblems   Cache results
                          repeat                  

  Tabulation              State dependencies can  Build results
                          be ordered              iteratively

  Knapsack DP             Choose/skip under       Track best result by
                          capacity or target      item and state

  Grid DP                 Paths through a grid    Derive cells from
                                                  predecessor states

  Subsequence DP          Longest/optimal         Track sequence states
                          sequence under order    
                          constraints             

  State-machine DP        Choices depend on a     Model each mode as a
                          small number of modes   state

  Bitmask DP              Small set with subset   Encode selected
                          state                   elements as bits
  -----------------------------------------------------------------------

### Trees

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  DFS                     Subtree information or  Recurse or use a stack
                          path exploration        

  BFS / level order       Depth or level-wise     Use a queue
                          processing              

  Lowest common ancestor  Shared ancestor         Combine information
                          relationships           from child paths

  Tree DP                 Answer depends on child Return and combine
                          subtrees                subtree states

  Rerooting DP            Need an answer for      Reuse information as
                          every possible root     the root changes
  -----------------------------------------------------------------------

### Graphs

  -----------------------------------------------------------------------
  Pattern                 Typical signals         Core idea
  ----------------------- ----------------------- -----------------------
  DFS / BFS               Connectivity,           Traverse with visited
                          reachability,           tracking
                          components              

  Multi-source BFS        Nearest source among    Seed the queue with all
                          many                    sources

  Topological sort        Dependencies in a DAG   Process zero-indegree
                                                  nodes or use DFS
                                                  ordering

  Shortest paths          Minimum-cost route      Choose algorithm based
                                                  on edge properties

  Union Find / DSU        Connectivity and        Maintain disjoint sets
                          grouping                

  Minimum spanning tree   Minimum-cost connection Use Kruskal or Prim
  -----------------------------------------------------------------------

### Greedy and optimization

-   **Greedy choice:** Make a locally optimal choice and prove it is
    safe.
-   **Binary search on answer:** Search a candidate answer when
    feasibility is monotonic.
-   **Two heaps:** Maintain lower and upper halves or two priority
    groups.

### Strings

-   **Trie:** Prefix queries and dictionary lookup.
-   **KMP:** Pattern matching using prefix/suffix information.
-   **Rolling hash:** Fast substring comparison, accounting for
    collisions.

### Math, bit manipulation, and advanced structures

-   Bitwise AND, OR, XOR, shifts, and masks.
-   GCD, LCM, prime testing, and sieve.
-   Modular arithmetic and combinatorics.
-   Fenwick tree / Binary Indexed Tree.
-   Segment tree and sparse table.
-   Disjoint Set Union.

Learn advanced structures when problem requirements motivate them; do
not treat the list as a requirement to memorize every implementation
immediately.

## 5. Common Pattern Combinations

  -----------------------------------------------------------------------
  Combination                         Typical use
  ----------------------------------- -----------------------------------
  Sliding window + HashMap            Longest/shortest substring under
                                      frequency constraints

  Prefix sum + HashMap                Count subarrays with a target sum

  Sorting + Two pointers              Pair/triplet sums and closest
                                      combinations

  Heap + HashMap                      Top-frequency or priority-based
                                      processing

  Binary search + Greedy              Minimize/maximize a feasible answer

  DFS + Memoization                   Search over repeated states

  BFS + State                         Shortest path with extra conditions

  Monotonic stack + DP                Boundary and accumulated-optimum
                                      problems

  Topological sort + DP               Dependency-based computation in a
                                      DAG

  DSU + Sorting                       Connectivity under increasing edge
                                      weights

  Backtracking + Pruning              Constraint-based combinations

  Trie + Backtracking                 Prefix-constrained word search
  -----------------------------------------------------------------------

For each combination, identify the responsibility of each component. For
example, sorting establishes order while two pointers exploit that
order.

## 6. Decomposing a Difficult Problem

1.  Identify the output and constraints.
2.  Reduce the problem to a smaller example.
3.  Identify entities and relationships.
4.  Separate the problem into subproblems.
5.  Solve a simpler version first.
6.  Look for repeated computation or repeated state.
7.  Identify whether order, contiguity, connectivity, or choices matter.
8.  Select candidate data structures.
9.  Define the state and invariant.
10. Combine patterns only when each has a clear role.
11. Prove why the approach works.
12. Test small and adversarial cases.

Useful questions:

-   Is the input a sequence, tree, graph, grid, or set of choices?
-   Does order matter? Must elements be contiguous?
-   Are we optimizing a quantity or counting possibilities?
-   Can the answer be built from smaller answers?
-   Are subproblems repeated?
-   Is there a monotonic property?
-   Do we need to maintain a moving range?
-   Are we repeatedly asking for a minimum or maximum?
-   Do dependencies impose an order?

## 7. Python Tools for DSA

  Tool                        Useful for
  --------------------------- ----------------------------------------------
  `list`                      Dynamic arrays, stacks, indexed access
  `dict`                      Key-value lookup, frequency maps, index maps
  `set`                       Membership and uniqueness
  `collections.Counter`       Frequency counting
  `collections.defaultdict`   Grouping and default values
  `collections.deque`         Queues and double-ended operations
  `heapq`                     Priority queues and heaps
  `bisect`                    Binary-search positions in sorted lists
  `enumerate()`               Index-value iteration
  `zip()`                     Parallel iteration
  `sorted()`                  Sorting with custom keys
  `functools.lru_cache`       Memoization
  `itertools`                 Iteration and combinatorial utilities

Understand operation costs and semantics rather than using a library
function without knowing what it does.

## 8. Implementation and Correctness Checklist

### Correctness

-   Does the solution solve the stated problem?
-   Are all required cases handled?
-   Are duplicates treated correctly?
-   Are boundaries correct?
-   Does the algorithm terminate?
-   Is the invariant true after each iteration?
-   Does the result have the required format?

### Python implementation

-   Are variable names meaningful?
-   Are indices and bounds correct?
-   Is mutation intentional?
-   Are default arguments safe?
-   Is recursion depth a concern?
-   Is the data structure appropriate?
-   Is there avoidable repeated work?

### Complexity

-   What is the time complexity?
-   What is the auxiliary-space complexity?
-   Is it expected or worst-case?
-   Does it fit the constraints?

## 9. Interview Communication Framework

### Before coding

-   Restate the problem to confirm understanding.
-   Check constraints and edge cases.
-   Explain a straightforward approach.
-   Identify its bottleneck.
-   Propose an optimization and justify it.

### While designing

Explain why the pattern fits, what state is maintained, what invariant
must hold, why the algorithm makes progress, and why it is correct.

### After coding

Walk through a normal example and a boundary case. State time and space
complexity, assumptions, and trade-offs.

If stuck, communicate what you know and test a smaller example rather
than silently guessing.

## 10. Practice Strategy: Learn, Attempt, Review, Re-solve

For each pattern:

1.  Learn the underlying idea.
2.  Trace a small example.
3.  Implement the basic technique.
4.  Attempt a problem without looking at the solution.
5.  Record where reasoning became difficult.
6.  Use a hint only after a genuine attempt.
7.  Study the reference solution.
8.  Close it and reimplement independently.
9.  Solve a variation.
10. Revisit the problem later.

### Spaced repetition

  Review            When
  ----------------- --------
  Initial attempt   Day 0
  First re-solve    Day 1
  Second re-solve   Day 3
  Third re-solve    Day 7
  Fourth re-solve   Day 14
  Later review      Day 30

Do not simply reread old code. Re-derive the solution before looking at
it.

### Problem journal template

  Field              Record
  ------------------ --------------------------------------
  Problem            Name or link
  Structure          Array, string, tree, graph, etc.
  Initial approach   First idea
  Bottleneck         Inefficiency or incorrect assumption
  Pattern            Main pattern and combinations
  Key invariant      What remains true
  Data structures    What you used and why
  Complexity         Time and auxiliary space
  Mistake            What you missed
  New insight        What you learned
  Next review        Planned re-solve date

## 11. Measure Progress

Track more than the number of problems solved.

  -----------------------------------------------------------------------
  Dimension               Developing              Strong
  ----------------------- ----------------------- -----------------------
  Understanding           Restates most problems  Quickly identifies
                          accurately              requirements and edge
                                                  cases

  Pattern recognition     Generates plausible     Recognizes structure
                          candidates              and justifies the
                                                  pattern

  Derivation              Can derive with hints   Derives independently

  Implementation          Correct after debugging Clear, correct
                                                  implementation

  Complexity              Identifies common costs Explains trade-offs
                                                  precisely

  Retention               Re-solves with          Re-solves independently
                          reminders               after a delay

  Communication           Explains approach and   Explains invariants,
                          complexity              correctness, and
                                                  trade-offs
  -----------------------------------------------------------------------

Record time to understand, derive, implement, number of hints,
independent test success, and ability to re-solve later. Use metrics to
identify bottlenecks; do not make speed the only measure.

## 12. Weekly DSA Routine

  Day         Main activity
  ----------- --------------------------------------------------------
  Monday      Learn/review a pattern; solve a representative problem
  Tuesday     Solve another problem using the same pattern
  Wednesday   Solve a variation or combine patterns
  Thursday    Study a new pattern and compare approaches
  Friday      Mixed problems without being told the pattern
  Saturday    Timed practice, review, and re-solving
  Sunday      Rest or light revision

Suggested three-hour session:

-   30 minutes: concept review.
-   60 minutes: first independent attempt.
-   45 minutes: second problem or variation.
-   30 minutes: correctness and complexity review.
-   15 minutes: re-solve or journal update.

## 13. 12-Week DSA Roadmap

  -----------------------------------------------------------------------
  Week                                Focus
  ----------------------------------- -----------------------------------
  1                                   Complexity, arrays, strings,
                                      hashing, linked lists, stacks,
                                      queues

  2                                   Searching, binary search, sorting,
                                      recursion, trees, heaps, graph
                                      fundamentals

  3                                   Hashing, frequency counting, two
                                      pointers, sliding window, prefix
                                      sums

  4                                   Applying the complete
                                      problem-solving framework to
                                      interview challenges

  5                                   Arrays, strings, hashing, prefix
                                      sum + HashMap, two pointers

  6                                   Binary search, sorting, intervals,
                                      stacks, monotonic stacks, queues

  7                                   Linked lists, recursion, trees,
                                      DFS, BFS

  8                                   Trees, graphs, connected
                                      components, heaps, priority queues

  9                                   Greedy algorithms, intervals,
                                      dynamic programming foundations

  10                                  Dynamic programming, graph
                                      traversal with state, shortest
                                      paths, topological sorting

  11                                  Advanced graph techniques, DSU,
                                      mixed-pattern problems

  12                                  Timed challenges, mixed problems,
                                      revision, and mock interviews
  -----------------------------------------------------------------------

This is a progression, not a deadline to master every topic. Revisit
weak areas as needed.

## 14. Common Mistakes to Avoid

-   Memorizing solutions instead of deriving them.
-   Selecting a pattern based only on a keyword.
-   Skipping the brute-force baseline.
-   Ignoring input constraints.
-   Coding before understanding the invariant.
-   Using a complex data structure without a clear reason.
-   Treating an editorial as proof of personal mastery.
-   Ignoring edge cases.
-   Failing to analyze space complexity.
-   Solving many problems but never revisiting them.
-   Over-optimizing before establishing correctness.
-   Writing code that is difficult to explain.
-   Confusing familiarity with independent problem-solving ability.

## 15. Final Interview Readiness Checklist

Before considering a topic reasonably strong, check whether you can:

-   Explain the underlying data structure or algorithm.
-   Describe common operations and complexity.
-   Recognize when it is useful and when it is unsuitable.
-   Implement it in Python.
-   Solve a new problem using it.
-   Explain the key invariant.
-   Test edge cases.
-   Compare it with a simpler alternative.
-   Re-solve a representative problem after a delay.

For overall interview readiness, practise explaining your thinking aloud
and completing mixed problems where the pattern is not provided.

## Closing Principle

The goal is not to memorize every DSA pattern. The goal is to develop a
reliable way of thinking:

**Understand → Constrain → Brute Force → Find the Bottleneck → Recognize
→ Design → Implement → Test → Analyze → Review.**

Repeat this process until it becomes your natural response to an
unfamiliar problem.
