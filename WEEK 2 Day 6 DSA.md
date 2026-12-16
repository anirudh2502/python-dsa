## ++WEEK 2 Day 6 DSA++  
  
## ++What makes an algorithm greedy?++  
Greedy algorithms are a class of algorithms that make locally optimal choices at each step with the hope of finding a global optimum solution.  
- At every step of the algorithm, a choice is made that looks the best at the moment.   
- After making a choice, check for constraints (if any) and keep picking until the solution is found.   
They do not always give the best solution.  
### ++Steps++ —  
1. Start with the initial state of the problem  
2. Consider all the options available at the moment   
3. Choose the option that seems the best at the moment, regardless of the future consequences (this is the “greedy” part)  
4. Move to the new state based on the chosen option  
5. Repeat steps until goal state is reached or no further progress is available  
  
  
  
## ++Local choice versus global optimality:++  
A local choice picks the best option within an immediate step, whereas global optimality is the best feasible outcome across the entire search space.  
- Local choices evaluate nearby candidates; global optimality compares every feasible point in the domain   
- Every global optimum is also called locally optimum, but the reverse only holds when the problem’s structure guarantees  
- Local methods (greedy, gradient-based) run fast and scale well, while exact global search can be expensive  
  
  
  
## ++Sorting + Greedy:++  
A greedy algorithm solves problems by making the best choice at each step. Instead of looking at all possible solutions, it focuses on the option that seems the best at the moment.   
How to identify greedy problems —   
- Can the problem be broken into smaller parts?  
- Will choosing the best option at each step lead to the best overall solution?  
***Sorting*** is a way to solve greedy problems.   
1. **Job sequencing**:  in order to maximise profits, prioritise jobs with higher profits —> sorting in descending order   
2. **Activity selection**: to maximise the number of non-overlapping activities, prioritise activities that end earlier —> sorting in ascending order based on ending times  
3. **Fractional knapsack**: basic idea is to calculate profit/weight ratio for each item and sort them, then take the item with the highest ratio and add them as much as we can   
4. **Kruskal algorithm**: to find the Minimum Spanning Tree (MST), prioritise edges with the smallest weights o minimise overall cost; started by sorting all the edges in ascending order based on their weights.   
  
  
  
## ++How to validate a greedy approach?++  
A greedy approach must always be backed by a proof. This is usually done using techniques such as -   
- Mathematical induction   
- Exchange argument   
- Proof by contradiction   
These methods ensure that the locally optimal choices made at each step indeed lead to a globally optimal solution. Without such proof, the approach may fail on unseen cases even if it works on examples.   
  
  
  
## ++Greedy algorithm v/s exhaustive search:++  

| Greedy algorithm  | Exhaustive search (brute force) |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| May not always provide an optimal solution  | Always guarantees the exact global optimal solution  |
| Doesn’t evaluate multiple subproblems  | Evaluates all possible candidate combinations independently without storing subproblem results |
| Doesn’t involve backtracking  | Heavily relies on backtracking/recursion to explore and undo choices  |
| Suitable for large inputs where a locally optimal choice safely leads to a global optimum  | Suitable only for very small input sizes or when no optimal algorithm exists |
| Eg: activity selection, Kruskal’s MST | Eg: traveling salesperson problem, 0/1 knapsack  |
  
  
  
  
## ++Dynamic programming:++  
It is a commonly used algorithmic technique used to optimise recursive solutions when same subproblems are called again.  
- The core idea is to store solutions to subproblems so that each is solved only once  
- There are two ways to store results, top-down (memorisation) and bottom-up (tabulation)   
  
### ++Optimal substructure:-++  
The property means that we use the optimal results of subproblems to achieve the optimal results of the bigger problem.   
A problem has optimal structure if —  
- If the optimal solution of the problem can be built using the optimal solution of smaller subproblems.   
***Instead of trying every possible way to solve subproblems, solve small problems optimally, combine them and get the final optimal answer.***  
++Eg++:   
![destination node. We can break this problem down into smaller subproblems:](Attachments/B434C68D-7D10-4281-A370-8EEE672AC945.png)  
  
### ++Overlapping subproblems:- ++  
The same subproblems are solved repeatedly in different parts of the problem   
++Eg++:   
![need to compute the Fibazace numbis at indices n-and-? Tha means that the subproblem of comauting](Attachments/03C59EEC-BE1A-4937-8C21-69DB080BD4B1.png)  
  
