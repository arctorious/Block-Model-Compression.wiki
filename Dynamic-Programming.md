### What is Dynamic Programming

Dynamic Programming is a optimization method to simplify a complex problem into simpler sub-problems in a recursive manner, and store the results of the subproblems to reduce the need for additional computation.
There are 2 main approaches employed in Dynamic Programming:

**Top-Down Approach (Memoization)**: In this approach, the problem is solved recursively by breaking it down into smaller subproblems. To avoid solving the same subproblem multiple times, a data structure (typically a table or array) called a memoization table is used to store the results of previously solved subproblems. When a subproblem is encountered, the algorithm checks the memoization table first and uses the stored result if available, otherwise, it computes the solution and stores it for future use.

**Bottom-Up Approach (Tabulation)**: In this approach, the problem is solved iteratively by building the solution from the smallest subproblems to the largest. A table or array is used to store the solutions to subproblems, starting with the smallest subproblems and gradually working up to the larger ones. This approach is often more space-efficient than the top-down approach because it only requires storage for the necessary subproblems. 

### Our Dynamic Programming implementation

Our dynamic Programming method utilizes tabulation to iterate through each cell of every sub-block and calculate the biggest possible sub-block based on the position of each cell. After making the DP table for a subblock, the algorithm looks at 6 possible ways to split up the cube. It then iterates through the dynamic programming array in reverse order and prints the best sub-blocks. Memoisation is used in conjunction to minimise algorithm time even as it is checking more sectioning methods. The algorithm fails to run the brute-force approach for the databases with high amount of data due to the long execution time.

### Complexities
It is greedy although it takes linear time to build and print out the ideal subblock in a top down manner (memoisation). 
Time complexity: O(n) Space complexity: O(n) where n is size of input block
It trumps compression rate along all the algorithms developed by the team so far.

### Future developments

Dynamic programming has been optimised and finalised as of Sprint 4, currently working for Input, Fast and Combinatiorial. As of now, it integrates with test inputs of non-cubic sub blocks as well.