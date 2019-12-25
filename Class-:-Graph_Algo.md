The class holds a single graph and you can perform algorithm on those graphs.

***
Graph_Algo has this parameter :
* **graph** - holds the graph.

Graph_Algo has those constructors:  
* **Graph_Algo** - inits empty graph.

The methods that can be used on Graph_Algo object:
* **init(graph g)** - Initiates the graph with the given graph, shell copy.
* **init(String file_name)** - Initiates the graph from a file, the file should be serialized by the java serialization of Graph_Algo.
* **save(String file_name)** - saves the current graph to a file, serialize it and it should be readable with init.
* **isConnected()** - returns if the graph is connected, if every node can get to every other node.
* **shortestPathDist(int src, int dest)** - returns the shortest distance from source to destination using Dijkstra algorithem.
* **shortestPath(int src, int dest)** - returns a List of the nodes that needed to pass in the shortest path from source to destination using Dijkstra.
* **TSP(List<Integer> targets)** - with a given List of keys of vertexs, will create the shortest path that pass through all the vertexs in the list.
* **copy()** - returns the deep copy of the graph.


 
