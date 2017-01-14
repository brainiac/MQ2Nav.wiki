## /navigate (or /nav for short)

The following commands are available for /nav:

### navigational commands

    /nav id #

Create a new navigation path to the spawn with the specified id and begin following it.

    /nav X Y Z

Create a new navigation path to the given coordinates and begin following it. These coordinates are consistent with the position reported by /loc

    /nav pause

Toggles pause state on the current navigation path.

    /nav stop

Stops following the current navigation path.

    /nav target

Create a new navigation path to the current target and begin following it.

### navmesh commands

    /nav reload

Reloads the current navmesh. In most cases the navmesh will automatically reload when changes are detected, but this will force the mesh to reload for the current zone.



### utility commands

    /nav help

shows the in-game /nav command help

    /nav recordwaypoint <waypoint name> <waypoint description>

Creates a new waypoint at the current position with the given name and description. Be sure to use quotes if you want to use spaces.

    /nav load
    /nav save

Loads or saves settings

    /nav ui

toggles the in-game MQ2Nav overlay.


