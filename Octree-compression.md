#### What is an Octree?

An octree is a hierarchical data structure used primarily in computer graphics, computer vision, and other fields to represent and efficiently process three-dimensional data. The term "octree" is derived from "oct" (meaning eight) and "tree," reflecting the structure's division of 3D space into octants (eight subdivisions) in a tree-like manner.

An octree works similarly to a binary tree, but instead of dividing data into two subsets at each level, it divides the space into eight smaller regions (octants). Each octant can be further subdivided into eight smaller octants if needed, creating a hierarchical structure.

In computer graphics and computer vision, octrees are often used for tasks such as:

Volumetric Data Representation: Octrees can efficiently represent volumetric data like 3D images or voxel data. Each level of the octree represents a different level of detail, with the root representing the entire 3D space and subsequent levels representing progressively smaller subdivisions.

Collision Detection: Octrees are used in collision detection algorithms to speed up the process of determining whether objects intersect in a 3D scene. By organizing objects into octants, it's possible to quickly eliminate large portions of the scene from consideration when checking for collisions.

Space Partitioning: Octrees can partition 3D space to accelerate rendering and visibility determination in graphics applications. This is especially useful in cases where some parts of the scene are occluded from certain viewpoints.

Level of Detail (LoD): Octrees can be used to manage different levels of detail for objects in a scene. As you move farther from an object, its representation in the octree can change to a coarser level of detail, optimizing rendering performance.

Ray Tracing: Octrees can be employed in ray tracing algorithms to accelerate the traversal of rays through a 3D scene, allowing for efficient ray-object intersection testing.

Octrees are highly flexible and adaptable structures that can be tailored to suit different applications' needs. They provide a balance between spatial partitioning and efficient storage, making them valuable tools for managing and processing 3D data.

#### Octree application for map compression

An Octree is a useful data structure for representing a mapped region because it can reduce storage size for regions of the map that contain uniform data. A uniform region can be represented using a single node in a tree. This sparse representation is efficient in terms of storage.

### Our Octree implementation

The Octree splits each input block into four sub blocks with the same dimension. It compares whether the sub blocks are different to each other, if there is a difference, then it will recurse on the sub blocks and perform the same operation. Until the input block is the same, and then the compression will be outputted with the dimension of the input block. The addition to this function is, the sub block will compare adjacent blocks, via the aggregate function. The sub block will combine with the adjacent block with the same elements, stop the recursion and outputs the compressed result from the combined block. As of now, the octree implementation works well for datasets from Intro, Fast and Combinatorial.

#### Interface

#### Complexities
Time complexity : O(nlogn)

### Future developments
Attempts to make octree work for hidden competitions is in progress.
