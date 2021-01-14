### NodeData 

This class represents a node in a graph.
Each node has its own weight, id and position and

### Data Structor & Fields:

int key that represents the id of the vertex.
tuple pos that represents the position of the vertex.
float weight that which used for dijkstra algorithm
str info that which used for dijkstra algorithm
int counter_edges_in which represents all of the edges coming in the vertex.
int counter_edges_out  which represents all of the edges coming out of the vertex.

### Functions:

get_key- return the key (id) associated with this node.
get_pos- return the location of this node
set_pos- location  (position) of this node. Allows changing this node's location,
get_weight- returns the weight associated with this node used for algorithm
set_weight- Allows changing this node's weight,weight - the new weight
get_info- return the remark (meta data) associated with this node.
set_info- Allows changing the remark (meta data) associated with this node.
get_counter_edges_in- return the counter of the edges in to this node
set_counter_edges_in- update the counter of the edges in to this node
get_counter_edges_out- return the counter of the edges out from this node
set_counter_edges_out- update the counter of the edges out from this node
encoder- use for conversion of json
















