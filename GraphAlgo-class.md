### This class GraphAlgo.py that implements GraphAlgo abstract that represents an interface that represent futnction and algorithms on the graph. <br />
### example of the algorithms: shortest path, connected component and more .
<br />
<br />



# GraphAlgo class 
| Method  | Description  |
| :------ |:-------------| 
| get_graph | return: the directed graph on which the algorithm works on|
| load_from_json(str file_name)| loads a graph from a json file.|
| save_to_json(str file_name)| save the graph in JSON format to a file|
| shortest_path(int src, int dst)| returns the shortest path from node src to node dst using Dijkstra's Algorithm|
| connected_component(int key)| finds the Strongly Connected Component(SCC) that node key is a part of |
| connected_components()|Finds all the Strongly Connected Component(SCC) in the graph |
| plot_graph()| Plots the graph.If the nodes have a position, the nodes will be placed there.Otherwise, they will be placed in a random but elegant manner|
| __encoder()| This method help to building a json object in our format.note: use in the save function |
| __dijkstra(NodeData)| private function, part of the shortest_path function |
