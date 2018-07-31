Welcome to the 3D_A-Star_Pathfinding wiki!

__About:__

This pathfinding solution was created to be used with objects that can move in 3D rather than just on 2D planes.
Here I will go over how it works, some of the features, limitations, and how to set it up in your project.

This pathfinding solution uses the A* heuristic search algorithm to find paths through a grid of nodes. 

__Usage:__

It first requires an area for the pathfinding to work in. This is determined by the "Grid World Size" attribute in the "NodeGrid" class, to visualise this area you can tun on the "Visualise Volume" attribute, this will show you a white box around the area the pathfinding will work in:

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/Scene.PNG)

After you have set the "Grid World Size" the class needs to know what areas the units cannot path through, this is defined by the "Unwalkabe Mask" set this to the appropriate layers (in the example scene I have created an "Environment" layer to hold my structures). Once this is done we can use the "Visualise Collision" attribute to check it's on the correct areas on play it will look like this:


__Usage:__
1. Create an empty object with NodeGrid, Pathfinding and PathRequestManager scripts.
  - Node grid script controls the area to pathfind in.
  - Pathfinding uses the A* algorithim to produce the paths.
  - Path Request Manager handles the requests for paths from the units and distributing the paths from pathfinding.
2. Set the unwalkable 