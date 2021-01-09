# GraphAlgo
>inherit from the abstract class GraphAlgoInterface
this class represents the directed weighted algorithms in the graph

## Fields and Data Structors:
* DiGraph _graph_ which is the graph the class is working on.

## Functions:
* A regular init function.
* A function that is allowing to get the graph.
* A function that is allowing to load a graph from a given json format into a GraphAlgo object.
The function is using the "with open" function, the "load" function and the json library in a try block to perform and catches all relevant exceptions.
Then it is taking the object apart into vertex and edge and connects them accordingly.
The function returns True if the action succeeded.
* A function that is allowing to save the current graph in a json format.
The function is using the "with open" function, the "dump" function and the json library in a try block to perform and catches all relevant exceptions.
Also it is using the encoder function that turns the edges and the vertices to a dictionary so the "dump" function will be able to perform.
The function returns True if the action succeeded.
* A function that is returning the shortest path between two vertices in the graph- the path itself and the distance.
The function will return an empty path and a distance of infinity if:
1. There is no valid path between the two given vertices.
2. One of the vertices or both of them if not in the graph.

The function will return an empty path and a distance of zero if:
1. The two given vertices are the same.

The function is using the Dijkstra's algorithm in the [Special Algorithms](Special%20Algorithms) section.
* A function that is returning the component of the given vertex.
The function will return an empty list if:
1. The current graph is uninitialized.
2. The given vertex is not in the graph.

The function is using the Tarjan's Algorithm in the [Special Algorithms](Special%20Algorithms) section.

* A  function that is returning all the SCC in the graph. 
The function will return an empty list if:
1. The current graph is uninitialized.

The function is using the Tarjan's Algorithm in the [Special Algorithms](Special%20Algorithms) section.

* A function that draws the graph.
The function is creating a [Visual](visual) object an it is doing all the painting work.

* A function that returns true if two AlgoGraphs are equals by all fields.