### NodeData 

This class represents a node in a graph.<br />
Each node has its own weight, id and position ,info, counter_edges_out and counter_edges_in  <br />
<br />

<br />
int key that represents the id of the vertex.<br />
tuple pos that represents the position of the vertex.<br />
float weight that which used for dijkstra algorithm<br />
str info that which used for dijkstra algorithm<br />
int counter_edges_in which represents all of the edges coming in the vertex.<br />
int counter_edges_out  which represents all of the edges coming out of the vertex.<br />
<br />

Functions:
<br />
get_key- return the key (id) associated with this node.<br />
get_pos- return the location of this node<br />
set_pos- location  (position) of this node. Allows changing this node's location,<br />
get_weight- returns the weight associated with this node used for algorithm<br />
set_weight- Allows changing this node's weight,weight - the new weight<br />
get_info- return the remark (meta data) associated with this node.<br />
set_info- Allows changing the remark (meta data) associated with this node.<br />
get_counter_edges_in- return the counter of the edges in to this node<br />
set_counter_edges_in- update the counter of the edges in to this node<br />
get_counter_edges_out- return the counter of the edges out from this node<br />
set_counter_edges_out- update the counter of the edges out from this node<br />
encoder- use for conversion of json<br />
