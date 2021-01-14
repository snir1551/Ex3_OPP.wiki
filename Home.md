
## About the project:
* At this project have 3 abstract class that represents an interface : GraphAlgoInterface.py ,GraphInterface.py , NodeDataInterface.py <br />

  DiGraph.py implements GraphInterface interface  <br />
  GraphAlgo.py implements GraphAlgoInterface interface <br />
  NodeData.py implements NodeDataInterface interface <br />

* we created Directed Weighted Graph but in python instead of java, and add a new methods(strong connected components etc) <br />
* we added the ability to plot graph and saving the graph to a json format and loading a graph from a json format. <br />
* Comparing the graph performance vs NetworkX library and The java implementation from Ex2. <br />




### About the project:
At this project have 3 abstract class that represents an interface : GraphAlgoInterface.py ,GraphInterface.py , NodeDataInterface.py<br />
<br />
DiGraph.py implements GraphInterface interface <br />
GraphAlgo.py implements GraphAlgoInterface interface <br />
NodeData.py implements NodeDataInterface interface <br />
we created Directed Weighted Graph but in python instead of java, and add a new methods(strong connected components etc) <br />
we added the ability to plot graph and saving the graph to a json format and loading a graph from a json format. <br />
Comparing the graph performance vs NetworkX library and The java implementation from Ex2. <br />

# PART 1
At this part, we create class DiGraph.py that implements GraphInterface abstract that represents an interface that represent a directed Weighted Graph.
<br />
At This section we deals with the structure of the vertices,edges,weight and neighbors of the nodes <br />
The vertex that represents a node in a graph. Each node has its own weight, id and position and info,counter_edges_in,counter_edges_out. <br />
The graph represents a directional weighted graph. Each graph builds from nodes that are connected by edges.(dictEdgeOut and dictEdgeIn) <br />
unit test.<br />

# Part 2:
At this part, we create class GraphAlgo.py that implements GraphAlgo abstract that represents an interface that represent futnction and algorithms on the graph. example of the algorithms: shortest path, connected component and more . <br />
In addition, the ability to plot graph(The Visual painting of the graph) and saving the graph to a json format and loading a graph from a json format <br />
unit test. <br />

# Part 3:
At this project we comparing the graph performance vs NetworkX library and The java implementation from Ex2. the results: <br />

<img src="https://github.com/snir1551/Ex3_OPP/blob/master/resource/connected_component.JPG" alt="connected component">
<img src="https://github.com/snir1551/Ex3_OPP/blob/master/resource/connected_components.JPG" alt="connected components">
<img src="https://github.com/snir1551/Ex3_OPP/blob/master/resource/shortestpath.JPG" alt="shortest path">

# Project structure:
<img src="https://github.com/snir1551/Ex3_OPP/blob/master/resource/diagram.png" alt="UML">


