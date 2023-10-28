### What is Dynamic Programming

Dynamic Programming is a optimization method to simplify a complex problem into simpler sub-problems in a recursive manner, and store the results of the subproblems to reduce the need for additional computation.

### Our Dynamic Programming implementation

Our dynamic Programming method utilizes tabulation to iterate through each cell of every sub-block and cal-culate the biggest possible sub-block based on the position of each cell. It then iterates through the dynamic programming array in reverse order
and prints the best sub-blocks.

### Interface

### Complexities
It is greedy although it takes linear time to build and print out the ideal sub block in a top down manner. 

### Future developments

Dynamic programming has been mostly finalised in the previous sprint but bugs are still being addressed in the current sprint to work for non-square cubes.
