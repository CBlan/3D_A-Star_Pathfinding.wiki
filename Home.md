Welcome to the 3D_A-Star_Pathfinding wiki!

__About:__
This pathfinding solution was created to be used with objects that can move in 3D rather than just on 2D planes.
Here I will go over how it works, some of the features, limitations, and how to set it up in your project.

This pathfinding solution uses the A* heuristic search algorithm to find paths through a grid of nodes. 

`It first requires an area for the pathfinding to work in. This is determined by the "Grid World Size" attribute in the "NodeGrid" class, to visualise this area you can tun on "Visualise Volume", this will show you a white box around the area the pathfinding will work in:`

`![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/Scene.PNG)`

__Usage:__
1. Create an empty object with NodeGrid, Pathfinding and PathRequestManager scripts.
  - Node grid script controls the area to pathfind in.
  - Pathfinding uses the A* algorithim to produce the paths.
  - Path Request Manager handles the requests for paths from the units and distributing the paths from pathfinding.
2. Set the unwalkable 