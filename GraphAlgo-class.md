### This class GraphAlgo.py that implements GraphAlgo abstract that represents an interface that represent futnction and algorithms on the graph. <br />
### example of the algorithms: shortest path, connected component and more .
<br />
<br />
Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph. <br />
Dijkstra Shortest Path Algorithm - (see at: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm). <br />

![Dijkstra_Animation (1)](https://user-images.githubusercontent.com/57791415/104537286-59c6a700-5622-11eb-8f9b-cb9b8f2fb263.gif)


Trajan's SCC Iterative Algorithm -  Finds the Strongly Connected Component(SCC) in the graph. <br />
(see at: https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm). <br />

![Tarjan's_Algorithm_Animation](https://user-images.githubusercontent.com/57791415/104537352-7ebb1a00-5622-11eb-8668-86510690cf31.gif)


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
