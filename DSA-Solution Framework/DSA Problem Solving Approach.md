# DSA Interview Problem-Solving Mental Framework

> **Goal:** Learn to convert unfamiliar, real-world scenarios into computational problems, recognise patterns, and develop correct, efficient solutions.

## 1. The SCOUT Mental Map

| Stage | Mental activity | Questions to ask |
|---|---|---|
| **S: Simplify** | Understand the scenario | What is actually happening? |
| **C: Convert** | Translate it into a computational problem | What are the inputs, outputs and constraints? |
| **O: Observe** | Identify patterns | Is this searching, grouping, scheduling, counting or optimisation? |
| **U: Uncover** | Choose an algorithm | Which data structure or algorithm fits? |
| **T: Test** | Validate and optimise | Does it work for edge cases and large inputs? |

**Principle:** Do not jump directly from the story to an algorithm. Understand the computational problem first.

## 2. Worked Scenario: Shopping Mall Billing Counters

**Scenario:** Customers arrive at a shopping mall at different times and occupy billing counters until their billing is complete. Find the minimum number of counters needed so that nobody waits.

### S: Simplify

Each customer occupies a counter during a time interval. We need the **maximum number of simultaneously overlapping intervals**.

### C: Convert

```python
arrival = [900, 940, 950, 1100, 1500, 1800]
departure = [910, 1200, 1120, 1130, 1900, 2000]
```

Times use HHMM notation. Expected output: **3**.

### O: Observe

- Is the task about counting simultaneous events?
- Would sorting the event times help?
- Can we process arrivals and departures in chronological order?

### U: Uncover

Possible approaches include brute-force interval comparison and a sorting-based sweep-line algorithm using two pointers. The sorting-based approach takes **O(n log n)** time.

### T: Test

- No customers or one customer
- All customers arriving together
- Unsorted times
- A customer arriving exactly when another leaves

**Clarify the boundary rule:** If a counter becomes free at the exact arrival time, can the arriving customer reuse it immediately? This affects event ordering.

## 3. Pattern-Recognition Map

| Real-world requirement | Computational pattern | Tools to consider |
|---|---|---|
| Find whether an item exists | Searching | Hash set, binary search |
| Find repeated occurrences | Frequency counting | Hash map |
| Find two matching items | Pair matching | Hashing, two pointers |
| Find a continuous period | Contiguous range | Sliding window, prefix sum |
| Find a maximum or minimum | Optimisation | Greedy, dynamic programming |
| Process requests in arrival order | Sequential processing | Queue |
| Undo the latest operation | Reverse-order processing | Stack |
| Handle highest-priority tasks | Priority management | Heap |
| Find the shortest route | Pathfinding | BFS, Dijkstra |
| Identify connected groups | Connectivity | DFS, BFS, union-find |
| Respect dependencies | Ordering | Graph, topological sort |
| Allocate limited resources | Scheduling | Sorting, greedy, heaps |
| Enumerate combinations | Exhaustive exploration | Backtracking |
| Avoid repeated calculations | Overlapping subproblems | Dynamic programming |

> These are clues, not automatic algorithm selections. The constraints and exact requirements determine the solution.

## 4. Six Questions Before Coding

1. **What is the problem really asking?** Remove the story and state the computational objective in one sentence.
2. **What information is given?** Identify inputs, outputs, data types, constraints and assumptions.
3. **Can I solve a small example manually?** Work through three to five elements.
4. **What is the simplest correct solution?** Start with brute force and explain why it works.
5. **Where is unnecessary work happening?** Look for repeated searches, calculations, comparisons and traversals.
6. **Which algorithm eliminates that work?** Select a data structure or technique only after understanding the bottleneck.

## 5. Public Problem-Practice Websites

| Platform | What to practise | Suggested use |
|---|---|---|
| [HackerRank: Algorithms / Implementation](https://www.hackerrank.com/domains/algorithms/implementation) | Story-based introductory problems such as Grading Students, Apple and Orange, Breaking the Records and Bill Division | Start here for scenario interpretation |
| [LeetCode: Problem Set](https://leetcode.com/problemset/) | Interview problems including Two Sum, Merge Intervals and Longest Substring Without Repeating Characters | Practise interview-style abstraction; initially hide topic tags |
| [Codeforces: Problem Set](https://codeforces.com/problemset) | Fictional story-driven competitive programming problems | Practise reasoning about unfamiliar scenarios |
| [GeeksforGeeks: Beginner DSA Sheet](https://www.geeksforgeeks.org/dsa/most-asked-dsa-interview-problems-for-beginners/) | Topic-wise beginner exercises across arrays, strings, stacks, queues and more | Strengthen fundamentals |

Additional reading: [GeeksforGeeks: Top 100 DSA Interview Questions](https://www.geeksforgeeks.org/dsa/top-100-data-structure-and-algorithms-dsa-interview-questions-topic-wise/).

## 6. Suggested Eight-Week Training Progression

| Week | Thinking skill | Example scenarios |
|---|---|---|
| 1 | Understanding and modelling | Student marks, billing, inventory |
| 2 | Searching and counting | Duplicate transactions, attendance |
| 3 | Pairs and ranges | Matching payments, sales periods |
| 4 | Sorting and scheduling | Meeting rooms, customer queues |
| 5 | Tracking and prioritising | Browser history, service requests |
| 6 | Relationships and connectivity | Road networks, social connections |
| 7 | Optimisation and decision-making | Resource allocation, delivery planning |
| 8 | Mixed interview scenarios | Unseen problems without topic hints |

This is a suggested teaching sequence, not a guarantee of interview readiness.

## 7. Reusable Daily Problem-Analysis Checklist

Copy this section into a GitHub issue for each problem.

### Understanding
- [ ] Explain the scenario in my own words.
- [ ] Identify the actual computational problem.
- [ ] Identify inputs and expected outputs.
- [ ] Identify constraints and assumptions.

### Modelling
- [ ] Create a small example.
- [ ] Solve the example manually.
- [ ] Identify important relationships.
- [ ] Identify possible edge cases.

### Problem-solving
- [ ] Develop a brute-force solution.
- [ ] Estimate its time and space complexity.
- [ ] Identify repeated or unnecessary operations.
- [ ] Consider suitable data structures.
- [ ] Develop a more efficient approach.

### Implementation
- [ ] Write the solution.
- [ ] Test normal cases.
- [ ] Test boundary cases.
- [ ] Analyse time and space complexity.

### Reflection
- [ ] Explain why the algorithm works.
- [ ] Identify the underlying DSA pattern.
- [ ] Identify another scenario using the same pattern.
- [ ] Record what I learned.

## 8. Reverse Problem Formulation

Train reasoning in **both directions**.

### Direction A: Scenario → Algorithm

**Scenario:** A delivery company needs the fastest route between two locations.

- Entities: Locations
- Relationships: Roads
- Representation: Graph
- Objective: Shortest path
- Candidates: BFS for unweighted graphs; Dijkstra for graphs with non-negative edge weights

### Direction B: Algorithm → Scenario

**Technique:** Sliding window.

Invent realistic scenarios that fit the technique:

1. Maximum electricity consumption across any consecutive seven days.
2. Busiest continuous 30-minute period in a shopping centre.
3. Longest continuous period without a failed transaction.

This teaches **why** a technique is useful, not just how to implement it.

## 9. Three Abilities to Develop

| Ability | Expected demonstration |
|---|---|
| **Problem abstraction** | Convert a story into a computational problem |
| **Pattern recognition** | Recognise candidate data structures and techniques |
| **Algorithmic reasoning** | Explain correctness, complexity and trade-offs |

**Takeaway:** The goal is not to recognise a question already solved. It is to recognise the structure of a problem never seen before.

---

*Designed as a reusable Markdown study guide and GitHub-friendly training resource.*
