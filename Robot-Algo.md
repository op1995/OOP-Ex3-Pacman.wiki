# Description
In this class we implemented the algorithms for the Automatic Option in the Game.

# Here we will explain the methods in the Class.

## Method 1 isOnEdge(Point3D p, Edge e, int type, DGraph g):
This method checks if a given fruit in on a given edge.
In this method we use another 2 method in order to check if a Fruit is on edge.
```
isOnEdge(Point3D p, Edge e, int type, DGraph g) {
	src = g.getNode(e.getSrc()).getKey();
	dest = g.getNode(e.getDest()).getKey();
	if(type<0 && dest>src) {return false;}
	if(type>0 && dest<src) {return false;}
	return isOnEdge(p, src, dest, g);
}
```
### Method 1.1 isOnEdge(Point3D p, int s, int d, DGraph g):
This method checks if a given point is on a line between two Nodes in a Graph.
In this method we use another 1 method in order to check if a Point is on a line between two Nodes in a Graph.
```
isOnEdge(Point3D p, int s, int d, DGraph g) {
        src = g.getNode(s).getLocation();
	dest = g.getNode(d).getLocation();
	return isOnEdge(p, src, dest);
}
```
#### Method 1.1.2 isOnEdge(Point3D p, Point3D src, Point3D dest):
This method checks if a given point is on a line between 2 Points.
```
isOnEdge(Point3D p, Point3D src, Point3D dest) {
	answer = false;
	destination = src.distance2D(dest);
	d1 = src.distance2D(p) + p.distance2D(dest);
	if(destination>d1-EPS2) {answer=true;}
		return answer;
	}
}
```
## Method 2 findEdge(Fruit f):
This method find the Edge of a given fruit.
In this method we pass on every edge and then we check if the fruit is on the Edge
with the isOnEdge(Point3D p, Edge e, int type, DGraph g) Method 1.

## Method 3 getClosestFruit(int robot, game_service game, DGraph gameGraph):
This Method finds the closest Fruit to a given Robot.
In This method we git a robot ID and we find the closest Fruit to the Robot using out Shortest Path Algorithm. 

If you want to know how our ** Shortest Path Algorithm ** works go to [The Maze Of Waze](https://github.com/IbrahemChahine/TheMazeOfWaze.git) and you will get more Information About the algorithm.