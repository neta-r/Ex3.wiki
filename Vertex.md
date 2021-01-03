# Node

## Data Structor & Fields:
* An int _key_ which represents the uniq key of the vertex.
* An int _random_key_ which represents the uniq key of the vertex in case a key has not been iserted.
* A dictionary _nei_ which represents the edged that are *coming out* of the vertex. The keys are the vertices' keys and the values are the edges weight.
* A dictionary _c_to_me_ which represents the edged that are *coming in* the vertex.  The keys are the vertices' keys and the values are the edges weight.
* A tuple _pos_ which represents the position of the vertex.
* An int _tag_ to be used freely.
* A double _weight_ which represents the weight of the node.
* A boolean _isVis_ which represents whether or not the vertex has been visited in the Tarjan's algorithm.
* A NodeData _pred_ which represents predecessor (father) node.


## Functions:
* A regular init function.
* Getter and setters. to all fields.
* A function that allows to a add an incoming edge to the vertex.
* A function that allows to a remove an incoming edge from the vertex.
* A function that allows to a add an outcoming edge to the vertex.
* A function that allows to a remove an outcoming edge from the vertex.