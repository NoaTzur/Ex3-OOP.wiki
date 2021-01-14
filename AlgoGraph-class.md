# AlgoGraph class

This class contains functions of algorithms that can be executable on DiGraph:

* ``` get_graph-> GraphInterface ``` - returns the directed graph on which the algorithm works on.

* ``` load_from_json(file_name: str) -> bool ``` - loads a graph from a json file, from file_name.
      returns true if the save was successful, flase other wise.

* ``` save_to_json(file_name: str) -> bool ``` - saves the graph in JSON format to a file to file_name.
      returns true if the save was successful, flase other wise.

* ``` shortest_path(id1: int, id2: int) -> (float, list) ``` - return the shortest path distance between 
      src node and dest node, calculates
      by the edges weights, and the relavent path (the keys of the nodes).
      this function is based on the Dijkstra algorithm:
      Dijkstra algorithm - at the beginning of the code, with for loop, we marks all nodes in the graph
      with Tag = INFINITY. the Tag label will represent the distance from the src node. src node Tag ==0.
      we used a PriorityQueue as a min-Heap, that will sort the values by the Tag label.
      first, the src node pushed into the queue. while the queue is not empty, iterate through all nodes 
      that connected to src node,and update its Tag to = parent_node_Tag(src in the beginning) + current 
      edge. After we going through all the nodes "neighbors" - mark it as visited so it wont checks it 
      again. to each node, we updates its parent (in dictionary that designated for it).
      When arriving to the dest node its Tag will be the summary of the shortest distance
      from src to dest thanks to the priority queue that poll the nodes that holds the smallest 
      Tag(distance).
      For more information about Dijkstra's algorithm, [click here](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) 
     
* ``` connected_component(id1: int) -> list ``` - Finds the Strongly Connected Component(SCC) that 
      node id1 is a part of.
      in this function, we are using is_connect function we wrote.
      is_connect function update the componentMark of the nodes to be the component 'family' they are 
      belongs to.
      (more information about how its done - in is_connect function description.
      after the marks of this field, we are iterates through all nodes and append to the list only the 
      nodes that marks with 0, this is the mark of the node associated to id1 key.

* ``` connected_components -> List[list] ``` - Finds all the Strongly Connected Component(SCC) in the 
      graph.
      This function is using is_connect function we wrote, is_connect function update the componentMark of 
      the nodes to be the component 'family' they are belongs to.
      (more information about how its done - in is_connect function description.
      after the marks of this field, we are iterates through all nodes and append to the upper list node 
      by node, when this components each node contains, represent the index in the list, in this index 
      there is another list, we append the key of the node with specific components mark to the list in 
      this index.
      in the end we get List[list] each list is a list of nodes keys that is in the same component.

* ``` is_connect(node: Node) ``` - Iterative function - marks each node with its 'family' components via 
      componentMark field each node have.
      we are using a queue, puts in the queue node(the node this function is getting as input) then - 
      while the queue isnt empty, pop an node from the queue (key of the node to be precisely) and iterate 
      through its 'neighbors'(nodes that an edges go from main node).
      and mark the componentMark of all neighbors in '-1'.
      then, iterate again, but now - on the edges going TO the main node. each node that have 
      componentMark == -1 AND existing in the edges going FROM main node (that means that they are 
      STRONGLY connected) only this nodes - we marks its componentMark to the number that counter is now 
      contains. after this process, all nodes that is the same strongly connected component will mark with 
      the same id number.
      after finishing with iterating through the current component of main node, increasing the counter 
      by one - for the next 'family' to be id with new mark.

* ``` plot_graph ``` -   
      in this function we drowe graph by matplotlib.
      we are iterate all the node in the graph , and then iterate again on all the node's neighbors
      we keep two variable-
      1 is dis - that calculated the distance between the main node and the neighbor node - with the help 
      of this variable we got the specific location for the arrows.
      2 is ans - that holds the average of the smallest dist and longest dist ,we used it for keeping 
      proportions of the arrow.
 
