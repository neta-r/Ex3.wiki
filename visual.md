# visual_g
this class is the class that choses the position to the vertices that has no position and the class that paint the graph.

## Fields and Data Structors:
* graph _graph_ - the graph that this class operates on.
* A list _left_ of all the vertices left to locate.
* A priority queue _xq_
* A priority queue _xy_

## Functions:
* A regular init function.
* A function that is organizing the range of the the frame the graph will be painting over.
First the function is sorting the vertices to 2 groups- vertices with position and vertices without position. The first group is being inserted to xc and yc list according to their x and y. The second group is being inserted to the _left_ list.
The function is checking if there are vertices in the xc and yc lists- If there isn't the graph is empty so the function will simply return nothing.
The two lists are being sorted and then one of 2 situations accoure:
* * If all the vertices has no position the function set the frame size to 0 until 7.
* * If not the function will set the frame size to the minimum x minus 0.5 to maximum x plus 0.5 and the same with the y's.