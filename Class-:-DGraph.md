The class holds a collection of vertex and edges which represents a Graph, implements graph interface.

***
 
Each DGraph has those set of parameters:
* **countEdges** - Integer value counts the amount of edges in the graph.
* **MC** - Integer value counts the amount of actions taken on the graph.
* **vertexs** - HashTable with key as Integer value represents the key of a vertex and value is the pointer to the actual vertex.
* **edgesPerVertex** - HashTable with node_data as key and value is a HashTable of edges with destination as key and edge_data representing the edge as value.

 
DGraph supports those constructors :
* **DGraph()** - creates empty graph and initiates all the parameters.


The methods that can be used on DGraph object:  
* **getNode(int key)** - returns node_data which is the vertex representing given key with O(1) time complexity.
* **getEdge(int src, int dest)** - returns edge_data which represents edge with given source and detestation with O(1) time complexity.
* **addNode(node_data n)** - Adds the given node to the graph with O(1) time complexity.
* **connect(int src, int dest, double w)** - with given source,distention and weight, creates a edge between source and destination with the given weight with O(1) time complexity.
* **Collection<node_data> getV()** - returns a collection representing all the nodes in the graph with O(1) time complexity.
* **Collection<edge_data> getE(int node_id)** - returns a collection representing all the edges of the given key of vertex with O(1) time complexity.
* **removeNode(int key)** - remove the node from the graph and all the adjacent edges from and to this node, runs in O(n) time complexity.
* **removeEdge(int src, int dest)** - remove the edge with of given source and dest, with O(1) time complexity.
* **nodeSize()** - returns the amount of vertexs.
* **edgeSize()** - returns the amount of edges.
* **getMC()** - returns the amount of actions taken on the graph.
