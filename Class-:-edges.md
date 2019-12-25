The class hold a edge from Source node to edge node.

***
Each edge has those set of parameters:

* **srcVertex** - Integer value that holds the key of the source vertex.
* **destVertx** - Integer value that holds the key of the destination vertex.
* **weight** - Double value that holds the weight of the edge.
* **metadata** - String value that holds a custom string that helps with algorithms.
* **tag** - Integer value that holds a number that helps with algorithms.

Edge supports those constructors :

* **edges()** - creates empty edge with empty parameters.
* **edges(int srcVertex,int destVerex,double weight)** - creates edge from Source to destination with given weight.
* **edges(int srcVertex,int destVerex,double weight,int tag)** - creates edge from source to destination with given weight and tag.
* **edges(edges other)** - copy constructor for edges.

The methods that Edge object supports :
* **getSrc()** - returns the source vertex key.  
* **getDest()** - returns the destination vertex key.  
* **getWeight()** - returns the Weight of the of the edge.  
* **getInfo()** - returns the metadata of the edge.  
* **setInfo(String s)** - sets the given string in the metadata. 
* **getTag()** - returns the tag of the edge.  
* **setTag(int t)** - sets the given tag.  