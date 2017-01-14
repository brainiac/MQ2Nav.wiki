## /navigate (or /nav for short)

The following commands are available for /nav. words in <braces> denote parameters. words in [brackets] denote optional parameters.

### navigational commands

    /nav id #

Create a new navigation path to the spawn with the specified id.

    /nav door <item_name> [click [once]]
    /nav door id <#> [click [once]]
    /nav door [click [once]]

Create a new navigation path to the given door target. If `click` is specified, interact the object upon arrival. If `once` is specified, the object will be interacted with only once. Otherwise it will be spammed.

`item_name` and `id` are optional arguments, the behavior of `/nav door` follows that of `/doortarget`. If no name or id is provided, then the current doortarget will be used.

    /nav item <item_name> [click [once]]
    /nav item id <#> [click [once]]
    /nav item [click [once]]

This command will navigate to ground items. It otherwise behaves the same as `/nav door`


    /nav <X> <Y> <Z>

Create a new navigation path to the given coordinates. These coordinates are consistent with the position reported by /loc

    /nav pause

Toggles pause state on the current navigation path.

    /nav stop

Stops following the current navigation path.

    /nav target

Create a new navigation path to the current target.

    /nav waypoint <waypoint>
    /nav wp <waypoint>

Create a new navigation path to the given waypoint.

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


