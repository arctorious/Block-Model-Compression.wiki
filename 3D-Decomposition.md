## What is 3D Decomposition
The 3D Decomposition algorithm looks at all the concave corners in a 3D structure and uses a greedy method to figure out the best way to separate the irregular sub-blocks into rectangular blocks for compression. 


## Our 3D Decomposition implementation
Our 3D decomposition method iterates all the concave edges and separators (plane or line) that can divide the 3d object into smaller parts, and calculate weights for the separators, removes unused separators, and finds the separators with the maximum weight. The separators are then used to create a graph, find an independent set and set the final walls. The separators and edges are then updated by removing those erased by the walls and splitting the remaining ones by the walls. After the loop, the method creates a map of walls, forms blocks using this map, and merges adjacent blocks. 

## Complexities
Worst case: time  O(XYZ + (X + Y + Z)^2), space O(2*XYZ), where XYZ is the parent block's dimension
Best case: time O(XYZ), space O(1) where no separators / edges are found
It trumps compression rate along all the algorithms developed by the team so far, but falls short of speed compared to other algorithms.

## Research
3d Block generator to make test cases stored as vectors, where 1 repersent a block and 0 repersent others:
[http://hoschl.cz/cyril/voxels/](http://hoschl.cz/cyril/voxels/)

Research Paper on 3d Binary Decomposition:
[3D decomposition](dml.cz/bitstream/handle/10338.dmlcz/147950/Kybernetika_55-2019-5_1.pdf)

## Future developments
3D Decomposition has been mostly finalised in the current sprint, working for Intro, Fast and Comb but may be optimised to face varying future test cases and expand on space and time complexity. 

