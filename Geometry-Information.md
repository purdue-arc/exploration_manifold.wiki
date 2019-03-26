Geometry is stored through the use of half-edges. These are documented pretty well online, but the idea is that it is an edge traveling in a certain direction, with links to the half-edges before, after, and opposite it.

## Why this Approach was Chosen

This is an efficient way to store a mesh, it allows us to store exploration information on the planes, and when a half-edge doesn't have a twin we know that it is a frontier

## Element Uniqueness
Each element is given a key when it is created. There are unique keys for quads, half-edges, and vertices. These are incrementally assigned when creating the geometry and allow one to track where they have been.