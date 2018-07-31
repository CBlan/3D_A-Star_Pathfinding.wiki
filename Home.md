Welcome to the 3D A* Pathfinding wiki!

## About:

This pathfinding solution was created to be used with objects that can move in 3D rather than just on 2D planes in Unity.
Here I will go over how it works, some of the features, limitations, and how to set it up in your project.

This pathfinding solution uses the A* heuristic search algorithm to find paths through a grid of nodes. 

For an in depth explanation of the A* algorithm and 2D implementation check out this [A* Pathfinding tutorial by Sebastian Lague](https://www.youtube.com/watch?v=-L-WgKMFuhE&list=PLFt_AvWsXl0cq5Umv3pMC9SPnKjfp9eGW&index=1)

# Usage:

First set up an empty game object in the scene and add "NodeGrid", "Pathfinding" and "PathRequestManager" scripts to it. Then the "NodeGrid" attributes can be set up as follows:

***

## Node Grid

**Grid World Size:**

The algorithm first requires an area for the pathfinding to work in. This is determined by the "Grid World Size" attribute in the "NodeGrid" class. To visualise this area you can tun on the "Visualise Volume" attribute. This will show you a white box around the area the pathfinding will work in:

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/Scene.PNG)

**Unwalkabe Mask:**

After you have set the "Grid World Size" the class needs to know what areas the units cannot path through. This is defined by the "Unwalkabe Mask". Set this to the appropriate layers (in the example scene I have created an "Environment" layer to hold my structures). Once this is done we can use the "Visualise Collision" attribute to check it is on the correct areas. 

On play it will look like this:

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/SceneCollision.PNG)

The grey boxes represent walkable areas and red represents unwalkable. Once we have checked it is correct, turn off "Visualise Collision" as it can be expensive to render.

**Node Radius:**

This controls the radius between each node in the grid. Lower values will result in higher resolution pathfinding (as there will be more nodes in the area) but comes at a performance cost. If the node radius is significantly smaller than your unit size and you are not using the "Weight Blur" option, it can result in the units pathing too tightly around corners. Too high a node radius will result in inaccurate pathfinding. A default of 0.5 is usually sufficient.

**Walkable Mask:**

This is the layer mask for areas of higher cost to move through (units will try not to move through these areas). To construct these areas, create objects with collision on their own layer that cover the areas you want to be less preferable, then assign this layer to the "Walkable Mask". I also like to turn off all interactions with this layer on the project physics matrix, so these areas don't interact with anything. Using these areas can cost performance.

**Without any "Walkable Mask" areas:**

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/NoBlurOrMask.gif)

**With "Walkable Mask" area:**

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/NoBlurWithMask.gif)

As we can see in the second example they will find a less optimal path to avoid moving through the blue area if possible.

**Walkable Mask Movement Penalty:**

This controls the weight of the nodes in the "Walkable Mask". Higher values make walking through the area less preferable.

**Weight Blur:**

This option blurs node weights onto adjacent nodes. Essentially making paths close to high weight objects less preferable. Using this option when calculating long or complex paths can be costly on performance.

**Without "Weight Blur":**

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/NoBlurWithMask.gif)

**With "Weight Blur":**

![](https://github.com/CBlan/3D_A-Star_Pathfinding/blob/master/ExampleImages/AStarGif.gif)

As we can see with weight blur on, the units prefer to path through open space rather than hugging objects.

**Weight Blur Size:**

This is the size of the blur (uses box blur algorithm). Higher values will blur the weights more, usually a value of 2 or 3 is sufficient.

**Obstacle Proximity Penalty:**

This will add weight to any unwalkable nodes when using "Weight Blur". Essentially making the units prefer to path in more open areas and hug walls less. The higher this value, the less preferable being close to unwalkable areas is.

***

Next add the "Unit" script to the object you want to move. (I also like to add a collier and rigidbody to stop it being able to pass through objects but it depends on your needs.) Now the "Unit" attributes can be set up as follows:

***

## Unit

**Path Update Move Threshold:**

This controls how far the target has to move before the unit requests a new path to the object. Lower values will result in the path being updated more frequently but can cost performance.

**Min Path Update Time:**

This controls the minimum amount of time between requests for new paths from the unit. The unit picks a random value in seconds between the two numbers in the array. This is to stop too many requests for paths at once from multiple units. The smaller these values, the more costly on performance.

**Target:**

This is the target the units will path to, this can be any transform, including a moving player.

**Turn Distance:**

This is the distance from corner nodes at which the unit will start turning. Higher values result in smoother paths but less accurate pathing.

**Turn Speed:**

This is how quickly the unit is capable of turning. Lower numbers result in less accurate pathing.

**Visualise Path:**

This allows visualisation of the units path (black line and boxes at corners). This can be buggy when drawing paths to moving targets but will not affect the units pathing.

**Note:**

The unit script also has an inbuilt stuck timer that isn't exposed. When the unit hasn't moved for a period of time it will destroy itself. This is to stop any unit that might have become stuck from requesting multiple unreachable paths and causing performance issues.
To disable this, find and remove or comment out `StartCoroutine(CheckIfStuck())` in the start function of the unit script. 

***

