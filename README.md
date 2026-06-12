## How the Code Works
This implementation uses **Kruskal's Algorithm** to construct a Minimum Spanning Tree (MST). 
1. **Sorting:** All edges are sorted by weight in ascending order.
2. **Disjoint Set (Union-Find):** We maintain a set of connected components; for each edge, we verify if the two nodes are already connected.
3. **Cycle Prevention:** If they are not connected, the edge is added, ensuring we achieve the lowest total network cost without forming any loops.
