### MeshGenerator tool
This is the tool use to generate nav meshes for everquest zones.
![MeshGenerator with west freeport mesh](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/meshgen-1.png)

### MQ2Nav with path
The MQ2Nav plugin will render an in game path indicating the route that it is currently taking. This can be seen through walls to help navigate tricky terrain

Example: climbing stairs to library in poknowledge
![climbing stairs to library in poknowledge](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/mq2nav-navpath-1.png)

Example: using waypoints to navigate from crescent reach spawn area to Blightfire Moors zone boundary
![climbing stairs to library in poknowledge](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/mq2nav-navpath-2.png)

### MQ2Nav destinations
MQ2Nav allows navigating to various kinds of destinations. It allow allows navigating to targetted door/switch objects and clicking them upon arrival.

Example: Navigating to Freeport POK stone using /doortarget. The destination object is highlighted and visible through walls.
![mq2nav example screenshot](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/mq2nav-navpath-door.png)

Example: Navigating to POK stone in Blightfire Moors using in game debug UI to target switch objects (WIP feature).
![mq2nav example screenshot](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/mq2nav-navpath-doors.png)

### MQ2Nav Navmesh Area Types
MQ2Nav supports marking areas of the map, to help customize navigation. In this example, a region of the navmesh has been blocked off, and two areas have been marked red with a higher cost, using a custom area. Also present in this example, the default color of navmesh tiles has been changed to green.

The Areas window can be found in the MeshGenerator tool under the 'Edit' menu.

Example: MeshGenerator with areas tool, placing an unwalkable area and two custom areas with modified cost
![mq2nav example screenshot](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/meshgen-areas.png)

Example: MeshGenerator with path testing tool, showing how the path will prefer areas with lesser cost.
![mq2nav example screenshot](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/meshgen-areas-test.png)

Example: MQ2Nav will follow the same rules for rendering areas and calculating paths
![mq2nav example screenshot](https://github.com/brainiac/MQ2Nav/raw/master/doc/screenshots/mq2nav-navpath-areas.png)