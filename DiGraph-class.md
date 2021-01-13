###  The graph represents a directional weighted graph. <br />
### Each graph builds from nodes that are connected by edges.(dictEdgeOut and dictEdgeIn)
<br />
<br />


# DiGraph class
| Method  | Description  |
| :------ |:-------------| 
| v_size()| Returns the number of vertices in this graph |
| e_size()| Returns the number of edges in this graph |
| get_all_v()| return a dictionary of all the nodes in the Graph|
| all_in_edges_of_node(int)| return a dictionary of all the nodes connected to (into) node_id|
| all_out_edges_of_node(int)| return a dictionary of all the nodes connected from node_id|
| get_mc(int)| Returns the current version of this graph,on every change in the graph state - the MC should be increased|
| add_edge(int id1,int id2,float weight)|  Adds an edge to the graph.param id1: The start node of the edge.param id2: The end node of the edge.param weight: The weight of the edge.return: True if the edge was added successfully, False o.w.Note: If the edge already exists or one of the nodes dose not exists the functions will do nothing)|
|add_node(int node_id, tuple)| Adds a node to the graph. node_id: The node ID.pos: The position of the node.return: True if the node was added successfully, False o.w./Note: if the node id already exists the node will not be added|
| remove_node(int)|gets the number of edges in the graph.|
| remove_edge(int id1,int id2)| Removes an edge from the graph.node_id1: The start node of the edge.node_id2: The end node of the edge.return: True if the edge was removed successfully, False o.w..Note: If such an edge does not exists the function will do nothing|
|.repr()| Returns a string representation of the graph|