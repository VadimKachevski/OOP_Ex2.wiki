This class will hold a vertex which is a node in the graph, implements node_data.

***
Each vertex has those set of parameters:  
* **key**- the ID of the vertex.
* **location**- the Location of the vertex, implemented with Point3D from class.
* **weight**- holds a double which represent the weight of the vertex, useful in some algorithms.
* **metadata**- hold a string value, useful for some algorithms.
* **tag**- hold a integer value, useful for algorithms.

Vertex supports those constructors : 
* **vertex()** - creates empty vertex without any parameters and every parameter is set to 0.
* **vertex(int key)** - creates a vertex with the specified key, rest of the parameters are empty.
* **vertex(int key,int x,int y)** - creates a vertex with the specified key and sets the location to the point x and y.
* **vertex(int key,Point3D location)** - creates a vertex with the specified key, and sets the given location.
* **vertex(int key,Point3D location,double weight)** - creates a vertex with the specified key, sets the location and given weight.
* **vertex(int key,Point3D location,double weight,int tag)** - creates a vertex with the specified key,sets the location,weight and tag.
* **vertex(vertex other)**- copy constructor for vertex.
* **vertex(node_data other)** - copy constructor for node_data.

The methods can be used on the vertex object :  
* **getKey()** - returns the key of the vertex.
* **getLocation()** - return the location as Point3D.
* **setLocation(Point3D p)** - sets the given location.
* **getWeight()** - returns the weight.
* **setWeight(double w)** - sets the given weight.
* **getInfo()** - returns the info.
* **setInfo(String s)** - sets the given info.
* **getTag()** - returns the tag.
* **setTag(int t)** - sets the given tag.