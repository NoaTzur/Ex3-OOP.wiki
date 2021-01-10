# This class represents an implementation of a graph.
### List of all function: 

* ``` v_size -> int ``` - returns the number of vertices in this graph

* ``` e_size -> int ``` - returns the number of edges in this graph

* ``` get_all_v -> dict ``` - return a dictionary of all the nodes in the Graph, each node is represented 
      using a pair  (key, node_data)

* ``` all_in_edges_of_node(id1: int) -> dict ``` - return a dictionary of all the nodes connected to (into) 
      node with id1 as key ,each node is represented using a pair (key, weight)

* ``` all_out_edges_of_node(id1: int) -> dict ``` - return a dictionary of all the nodes connected from 
      node with key id1 , each node is represented using a pair (key, weight)

* ``` add_edge(id1: int, id2: int, weight: float) -> bool ``` - adds an edge to the graph from src node to 
      dest node, the weight of this edge will be weight

* ``` add_node(node_id: int, pos: tuple = None) -> bool ``` - adds a node (with key = node_id) to the 
      graph. this node has a position in space (x,y)

* ```` remove_node(node_id: int) -> bool ``` - removes from the graph the node with key = node_id and all 
       the edges connected to and from this node

* ``` remove_edge(node_id1: int, node_id2: int) -> bool ``` - removes an edge from the graph (the edge 
      source node is node_id1 and destination node is node_id2

### Helper class we used - node_data class 

node_data class represent a node in the graph. 
each node has its own ```key```, a dictionary of the ```edges going from``` the main node to others <key: int, weight: float>, a dictionary of the ``` edges going into ``` the main node <key: int, weight: float>, location in space, and 2 fields that help us in the Algorothms class- ```tag``` and ```componentMark```.

```python  
def __init__(self, key: int, pos: tuple):
        self.key = key
        self.edgesFrom = dict()  # edges that going from the main node to others <key: int, weight: float>
        self.edgesTo = dict()  # reverse edges going to the main node <key: int, weight: float>
        self.tag = float('inf')
        self.location = pos
        self.componentMark = float('-inf') 
```
this class contains functions like - adding a node to the edgesFrom dictionary, adding node to the edgesTo dictionary, set the tag field, and so on .. 




