# SCOUT: DSA Problem-Solving Guide

## Purpose and workflow

Use this guide to turn an unfamiliar scenario into a well-defined
computational problem, propose an algorithm, and defend the reasoning
**before implementation**.

**Problem statement → SCOUT workout → review/refinement → implementation
→ testing → reflection**

Do not jump directly from a story to an algorithm. First understand and
model the computational problem.

## 1. The SCOUT mental map

  -----------------------------------------------------------------------
  Stage                   Mental activity         Expected outcome
  ----------------------- ----------------------- -----------------------
  **S --- Simplify**      Understand the scenario Plain-language
                          and remove irrelevant   computational objective
                          story details           

  **C --- Convert**       Define inputs, outputs, Precise problem
                          constraints,            definition
                          assumptions, examples,  
                          and model               

  **O --- Observe**       Examine structure,      Candidate approaches
                          relationships,          with reasons
                          operations, and         
                          candidate patterns      

  **U --- Uncover**       Design an algorithm and Pseudocode, invariant,
                          select supporting data  correctness argument
                          structures              

  **T --- Test**          Challenge the design    Reviewed, feasible
                          with dry runs, edge     design
                          cases, and complexity   
  -----------------------------------------------------------------------

SCOUT is iterative. A counterexample in Test may send you back to
Observe or Uncover.

## 2. S --- Simplify: understand the scenario

Ask: 1. What is happening in the story? 2. What result, decision, or
quantity is requested? 3. What does a successful answer mean? 4. Which
details are essential and which are narrative? 5. Is the task to find,
count, decide, optimize, order, group, or construct? 6. Is one answer
required, any valid answer, or all answers? 7. What do words such as
*consecutive*, *distinct*, *minimum*, *maximum*, *earliest*, and
*reachable* mean here?

**Expected output:** One or two sentences describing the computational
objective without the story.

## 3. C --- Convert: formalize the problem

### Inputs and outputs

Record input variables, types, meaning, output format, and whether empty
inputs, duplicates, negative values, or missing values are possible.

### Constraints and assumptions

Ask: - What is the maximum input size and value range? - Is the input
sorted or otherwise structured? - Are values unique? - Are there
multiple test cases? - Is memory constrained? - Is data static, or are
updates and repeated queries required? - Are there time, ordering, or
dependency constraints?

Do not invent constraints. Record missing details as assumptions or
clarification questions.

### Computational model

Identify whether the data is a sequence, string, collection,
interval/timeline, tree, graph, grid, or state space.

### Manual examples

Create at least three: a normal case, a small/boundary case, and a case
likely to expose a mistake. Determine outputs manually.

**Expected output:** Inputs, outputs, constraints, assumptions,
computational model, and examples.

## 4. O --- Observe: identify structure before choosing a pattern

### Structural questions

-   **Ordering:** Does order matter? Would sorting help? Must original
    order be preserved?
-   **Contiguity:** Is this a continuous range? Can a window expand and
    shrink?
-   **Lookup/counting:** Are there repeated lookups, frequencies, or
    previously seen values?
-   **Relationships:** Are there parent-child links, graph connections,
    dependencies, or connectivity?
-   **Choices/optimization:** Are choices enumerated? Do subproblems
    repeat? Can a local choice be proved safe? Is feasibility monotonic?
-   **Priority/processing:** Is the next smallest/largest item needed?
    Arrival order? Most recent unresolved item?

### Candidate pattern map

  -----------------------------------------------------------------------
  Requirement / structure Candidate patterns      Questions before
                                                  choosing
  ----------------------- ----------------------- -----------------------
  Find an item            Linear search, binary   Is data sorted? Are
                          search, hashing         lookups repeated?

  Count occurrences       Frequency map, sorting  Need counts or only
                                                  membership?

  Pair/complement         HashMap, sorting + two  Is sorting allowed?
                          pointers                Must indices be
                                                  preserved?

  Continuous range        Sliding window, prefix  Is the condition
                          sum                     compatible with a
                                                  moving window?

  Range queries/updates   Prefix sums, difference Static queries or
                          array, Fenwick/segment  frequent updates?
                          tree                    

  Overlapping intervals   Sorting, sweep line,    What happens at equal
                          heap                    endpoints?

  Next greater/smaller    Monotonic stack         What remains unresolved
                                                  during the scan?

  Arrival-order           Queue, BFS              Is it level-wise or
  processing                                      shortest path in an
                                                  unweighted graph?

  Repeated min/max        Heap                    Need full order or only
  retrieval                                       next priority item?

  Tree/graph exploration  DFS, BFS                Need depth, levels,
                                                  reachability, or
                                                  shortest unweighted
                                                  path?

  Dependencies            Topological sort        Is the dependency graph
                                                  a DAG?

  Connected groups        DFS, BFS, DSU           Are connections static
                                                  or added over time?

  Generate arrangements   Backtracking            What are choices,
                                                  constraints, and
                                                  pruning rules?

  Repeated subproblems    Dynamic programming     What is the state and
                                                  recurrence?

  Optimization            Greedy, DP, binary      Can greedy be proved
                          search on answer        safe? Is feasibility
                                                  monotonic?
  -----------------------------------------------------------------------

These are clues, not automatic selections. Generate at least two
candidate approaches where practical, including a straightforward
baseline.

**Expected output:** Candidate patterns with reasons and a justified
direction for further design.

## 5. U --- Uncover: design the algorithm

### Start with brute force

Describe the simplest correct method. Estimate its time and space. Does
it repeat searches, calculations, comparisons, or states?

### Identify the bottleneck

Name the exact operation that makes the baseline slow or unsuitable.

### Select data structures deliberately

For each structure, explain what it stores, which operation it makes
efficient, its relevant cost, and why a simpler alternative is less
suitable.

### State the algorithm

Write numbered steps or pseudocode, not necessarily Python code.

### Define the invariant

State what must remain true at a defined point in the algorithm. Explain
how each operation preserves it.

### Explain correctness and termination

-   **Initialization:** Why is the invariant true initially?
-   **Maintenance:** Why does each step preserve it?
-   **Termination:** Why does the algorithm stop?
-   **Result:** Why does the final state produce the required answer?

**Expected output:** Selected algorithm, data-structure rationale,
pseudocode, invariant, correctness explanation, and estimated
complexity.

## 6. T --- Test: challenge the design before code

Dry-run a normal case, smallest valid input, empty input if allowed,
duplicates, negative/zero values where relevant, sorted/reverse-sorted
data, no-solution/multiple-solution cases, and boundary conditions.

Choose cases relevant to the problem rather than applying every case
mechanically.

### Complexity reference

  Complexity   Common examples
  ------------ ---------------------------------------
  O(1)         Indexed access, stack top
  O(log n)     Binary search, heap insertion/removal
  O(n)         Single traversal, linear search
  O(n log n)   Efficient comparison sorting
  O(n²)        All pairs
  O(2ⁿ)        Enumerating subsets
  O(n!)        Enumerating permutations

State time, auxiliary space, worst/average/expected bounds where
relevant, and whether the solution fits the constraints.

### Review questions

1.  Does it solve the exact problem?
2.  Does it rely on an unstated assumption?
3.  Is the invariant valid throughout?
4.  Are equal values and boundaries handled?
5.  Does it make progress and terminate?
6.  Is complexity suitable?
7.  Is there a simpler approach with similar performance?

## 7. Submission gate: review before implementation

The participant submits SCOUT first. The reviewer checks problem
definition, constraints, examples, pattern justification, brute force,
bottleneck, data structures, algorithm precision, invariant,
correctness, and complexity.

Possible outcomes: - **Approved:** Move to implementation and testing. -
**Revise:** Update specified SCOUT stages and resubmit. -
**Clarification needed:** Resolve ambiguity before choosing an
algorithm.

A pattern name or plausible complexity is not proof that the workout is
complete.

## 8. After approval: implementation and testing

1.  Translate pseudocode into Python.
2.  Choose suitable structures (`list`, `dict`, `set`, `deque`, `heapq`,
    etc.).
3.  Implement with readable names and clear control flow.
4.  Test supplied examples.
5.  Add boundary and adversarial tests.
6.  Compare behavior with the approved algorithm.
7.  Analyze time and auxiliary space.
8.  Record bugs, fixes, and lessons.

If implementation exposes a design flaw, return to SCOUT and revise it.

## 9. Practice problem resources

  ----------------------------------------------------------------------------------------------------------------------------
  Resource                                                                                 Areas / use
  ---------------------------------------------------------------------------------------- -----------------------------------
  [HackerRank --- Algorithms](https://www.hackerrank.com/domains/algorithms)               Introductory, story-based
                                                                                           implementation and problem-solving

  [LeetCode --- Problem Set](https://leetcode.com/problemset/)                             Interview-style abstraction;
                                                                                           initially hide topic tags

  [Codeforces --- Problemset](https://codeforces.com/problemset)                           Unfamiliar scenarios and
                                                                                           constraint-heavy problems

  [GeeksforGeeks ---                                                                       Topic explanations and practice
  DSA](https://www.geeksforgeeks.org/learn-data-structures-and-algorithms-dsa-tutorial/)   

  [VisuAlgo](https://visualgo.net/en)                                                      Visualize data structures and
                                                                                           algorithms

  [Python documentation](https://docs.python.org/3/)                                       Verify Python language and library
                                                                                           behavior
  ----------------------------------------------------------------------------------------------------------------------------

Suggested process: choose a problem, hide its topic label/editorial,
complete SCOUT, submit for review, revise, then implement and test.
Respect each platform's terms when recording problem statements.

## 10. Participant SCOUT submission template

### Problem identification

-   Title:
-   Platform/link:
-   Date/participant:

### S --- Simplify

-   Scenario in my own words:
-   Computational objective:
-   What must the answer represent?

### C --- Convert

-   Inputs/types:
-   Expected output:
-   Stated constraints:
-   Assumptions:
-   Clarification questions:
-   Computational model:
-   Three examples and expected outputs:

### O --- Observe

-   Important structure/relationships:
-   Does order matter?
-   Is the range contiguous?
-   Repeated lookups/calculations?
-   Dependencies, priorities, or connectivity?
-   Candidate pattern 1 and why:
-   Candidate pattern 2 and why:
-   Brute-force idea:

### U --- Uncover

-   Brute-force steps and complexity:
-   Bottleneck:
-   Selected data structures and why:
-   Algorithm steps/pseudocode:
-   Invariant:
-   Correctness: initialization, maintenance, termination, result:
-   Time complexity:
-   Auxiliary space:

### T --- Test

-   Normal dry run:
-   Boundary dry run:
-   Adversarial case:
-   Assumptions challenged:
-   Potential failure points:
-   Does it fit constraints? Why?

### Review record

-   Reviewer feedback:
-   Changes requested:
-   Revised sections:
-   Status: Pending / Revise / Approved
-   Approval date:

### After approval --- implementation record

-   Python implementation:
-   Test cases/results:
-   Complexity confirmed:
-   Bugs/fixes:
-   Reflection:
-   Re-solve dates: Day 1 / 3 / 7 / 14 / 30

## 11. Reviewer rubric

Score each from 0 to 2.

  --------------------------------------------------------------------------
  Dimension         0                    1                 2
  ----------------- -------------------- ----------------- -----------------
  Simplify          Incorrect/unclear    Partly clear      Precise objective

  Convert           Inputs/constraints   Some ambiguity    Inputs, outputs,
                    missing                                assumptions
                                                           explicit

  Observe           Pattern guessed      Weak              Structure and
                                         justification     candidates
                                                           justified

  Uncover           Algorithm            Plausible but     Algorithm,
                    unclear/incorrect    incomplete        structures,
                                                           invariant clear

  Correctness       No convincing        Partial           Initialization,
                    reasoning                              maintenance,
                                                           termination,
                                                           result explained

  Test              No useful dry run    Basic example     Boundary and
                                         only              adversarial cases

  Complexity        Missing/incorrect    Partially         Time and
                                         accurate          auxiliary space
                                                           justified
  --------------------------------------------------------------------------

Suggested approval guideline: no zero in any dimension and reviewer
confidence in correctness and feasibility. The score supports feedback;
it does not replace judgment.

## 12. Suggested progression

  -----------------------------------------------------------------------
  Stage                   Thinking skill          Scenario families
  ----------------------- ----------------------- -----------------------
  1                       Understand and model    Student marks, billing,
                                                  inventory

  2                       Search and count        Duplicate transactions,
                                                  attendance

  3                       Pairs and ranges        Matching payments,
                                                  sales periods

  4                       Sorting and scheduling  Meeting rooms, customer
                                                  queues

  5                       Track and prioritize    Browser history,
                                                  service requests

  6                       Relationships and       Road networks, social
                          connectivity            connections

  7                       Optimization and        Resource allocation,
                          decisions               delivery planning

  8                       Mixed unseen problems   Problems without topic
                                                  hints
  -----------------------------------------------------------------------

**Takeaway:** Recognize the structure of a problem never seen before.
Simplify → Convert → Observe → Uncover → Test → Review → Implement →
Validate → Reflect.
