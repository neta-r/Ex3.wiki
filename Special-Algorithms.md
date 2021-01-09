# sp_algo
this class implements the Dijkstra's algorithm and the Tarjan's Algorithm.

## Functions:
* A Dijkstra function which implements the Dijkstra's.
The function is stacking all the vertices in the graph in a heap, then goes over the stack and pulling a vertex and visiting all of it's neighbors and marking them as visited. It calculates the weight between the current vertex to it's neighbor and each time saves the cheapest. Stopes when all the vertices has been visited. In the end of the function each vertex is marked with the shortest path to the chosen vertex.
* Between each round of the Dijkstra's algorithm operated the reset function which unmark all vertices.
* A Trajan class which implements the Tarjan's Algorithm:
* * A simple function that goes over all unvisited vertices in the graph and operate the DFS function on them.
* * A DFS function which mark the time the vertex has been visited and then stack the vertex' neighbors to go over them later. It calculates the weight between a vertex and it's neighbors and finds the root vertex of the component than store all of the vertices related in a list. If the given node is one of the vertices the function also marks the specific component for later.
* * A simple function that returns all the components after preforming the two functions above.
* * A simple function that returns the specific component of the chosen vertex after preforming the two functions above.
* * Between each round of the Tarjan's algorithm operated the reset function which unmark all vertices.