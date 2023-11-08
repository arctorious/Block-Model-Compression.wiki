## What is 3D Decomposition
The 3D Decomposition algorithm looks at all the concave corners in a 3D structure and uses a greedy method to figure out the best way to separate the irregular sub-blocks into rectangular blocks for compression. The algorithm iterates through each row and maps indices in the parent block to 'sub blocks'. When a contiguous row of blocks of the same type is encountered, it is merged to any contiguous block from the previous row. If this cannot be done, the block from the previous row is merged with a block from the previous slice.

viterbi 
## Our Dynamic Programming implementation
Our dynamic Programming method utilizes tabulation to iterate through each cell of every sub-block and cal-culate the biggest possible sub-block based on the position of each cell. It then iterates through the dynamic programming array in reverse order and prints the best sub-blocks. It has a significantly high compression rate for the test cases. It has a significantly high compression rate for the test cases.  Run-time is significantly slower than the runlength-encoding and the octree algorithm.

## Complexities
This process allows for somewhat effective compression in an O(n) time complexity where n is the number of blocks present in the parent block. 

## Future developments
Dynamic programming has been mostly finalised in the previous sprint but bugs are still being addressed in the current sprint to work for non-square cubes.