This class is a graphical user interface of a graph based on JFrame.  
The class extends JFrame and implementing ActionListner.

***
g_GUI has this parameter :
* **graph** - holds the graph.

g_GUI has those constructor :

* **public g_GUI()** - Initiates empty graph and starts the GUI.
* **public g_GUI(graph g)** - Initiates a graph with the given graph and starts the GUI, draws the Graph.

The methods that can be used on g_GUI object:
* **paint(Graphics g)** - paints the Graph in the GUI.

![](https://user-images.githubusercontent.com/57190865/71447536-26278f00-2738-11ea-9d44-532f2c0961d2.png)
In the top left corner you have **Options** you can choose which algorithm to run.
* **Draw graph** - draws the current graph again.
* **Draw from file** - Choose a file that represents a graph and draw it.
* **Save to file** - Save the current graph to a file format.
![](https://user-images.githubusercontent.com/57190865/71447581-b6fe6a80-2738-11ea-8435-246170236d80.JPG)
* **Check if graph is connected** - Checks if the graph is connected
![](https://user-images.githubusercontent.com/57190865/71447594-fdec6000-2738-11ea-916b-913c386450b6.JPG)
* **Find Shortest path** - Draws the shortest path from Source to destination.
![](https://user-images.githubusercontent.com/57190865/71447854-b7990000-273c-11ea-9cb2-177847e9b56e.JPG)
![](https://user-images.githubusercontent.com/57190865/71447856-c2539500-273c-11ea-85ed-abd5cd016fdb.JPG)
![](https://user-images.githubusercontent.com/57190865/71447862-cda6c080-273c-11ea-9fc4-8b7b68d5d731.JPG)
* **Find Shortest path distance** - display the shortest path distance from source to destination.
![](https://user-images.githubusercontent.com/57190865/71447854-b7990000-273c-11ea-9cb2-177847e9b56e.JPG)
![](https://user-images.githubusercontent.com/57190865/71447856-c2539500-273c-11ea-85ed-abd5cd016fdb.JPG)
![](https://user-images.githubusercontent.com/57190865/71447883-224a3b80-273d-11ea-8f0e-d9b21218df2f.JPG)
* **TSP enter all the nodes** - enter the nodes manually and find the shortest path that goes through all the nodes. enter DONE when you are done entering nodes.
![](https://user-images.githubusercontent.com/57190865/71448069-b6b59d80-273f-11ea-8497-4debc85298e0.JPG)
![](https://user-images.githubusercontent.com/57190865/71448070-b6b59d80-273f-11ea-8e2d-b2805370cc74.JPG)
![](https://user-images.githubusercontent.com/57190865/71448071-b6b59d80-273f-11ea-9e19-353f0f8279b3.JPG)
![](https://user-images.githubusercontent.com/57190865/71448073-bb7a5180-273f-11ea-9cfd-70e01bb27736.JPG)
![](https://user-images.githubusercontent.com/57190865/71448074-bd441500-273f-11ea-8c21-aa9a1e1ea1f8.JPG)
* **TSP from file** - find the file with a special format of keys separated with , and it will perform TSP on those nodes.
![](https://user-images.githubusercontent.com/57190865/71448135-9803d680-2740-11ea-8c8f-29d39b747805.JPG)
![](https://user-images.githubusercontent.com/57190865/71448138-9d612100-2740-11ea-8a78-3854b2c68203.JPG)
![](https://user-images.githubusercontent.com/57190865/71448074-bd441500-273f-11ea-8c21-aa9a1e1ea1f8.JPG)
