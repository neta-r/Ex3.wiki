# visual_g
this class is the class that choses the position to the vertices that has no position and the class that paint the graph.

## Fields and Data Structors:
* graph _graph_ - the graph that this class operates on.
* A list _left_ of all the vertices left to locate.
* A priority queue _xq_ sorted by the distance between the x of the source vertex and the x of the destination vertex. Check out the cor class below.
* A priority queue _xy_ sorted by the distance between the y of the source vertex and the y of the destination vertex. Check out the cor class below.

## Functions:
* A regular init function.
* A function that is organizing the range of the the frame the graph will be painting over.
First the function is sorting the vertices to 2 groups- vertices with position and vertices without position. The first group is being inserted to xc and yc list according to their x and y. The second group is being inserted to the _left_ list.
The function is checking if there are vertices in the xc and yc lists- If there isn't the graph is empty so the function will simply return nothing.
The two lists are being sorted and then one of 2 situations accoure:
* * If all the vertices has no position the function set the frame size to 0 until 7.
* * If not the function will set the frame size to the minimum x minus 0.5 to maximum x plus 0.5 and the same with the y's.
* A function that is creating the cor objects for the comparison from each adjacent pair of the sorted lists of xc and the xy. Check out the inner class cor below.
* A function that is allowing to random a position to each vertex that has no position in the _lest_ list.
Remainder- the xq and the yq lists are sorted by the distance between the x and y of the source vertex and the x and y of the destination vertex.
The function is setting the current vertex' x to be the distance of the first cor object in the xq divided by 2- The middle of the largest x's distance between two adjacent vertices.
The function is setting the current vertex' y to be the distance of the first cor object in the yq divided by 2- The middle of the largest y's distance between two adjacent vertices.
Also it is adding to the new 2 cor objects built from from the halved section of the last cor (the one that was used now).
* A function that draws the graph uses the matplotlib library. To draw the vertices the function is using the "scatter" function and to draw the edges the function is using the "arrow" function.

# cor
this class is the class that represents each pair of adjacent vertices.

## Fields and Data Structors:
* A float _coor1_ which represents the coordinate (x or y) of the source vertex.
* A float _coor2_ which represents the coordinate (x or y) of the destination vertex.
* An unsinged float _dist_ which represents the distance between _coor1_ and _coor2_.

## Functions:
* A regular init function.
* A getter to _dist_.
* A override of the eq function according to the cor's dist. Used to sort the priority queue.
* A override of the cmp function according to the cor's dist. Used to sort the priority queue.