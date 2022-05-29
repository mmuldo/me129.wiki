The `Map` class is our graph abstraction, where `Intersection`s are the nodes and "streets" are the edges.

## `Intersection`

### Attributes
* tuple representing the integer coordinates (e.g. (3, 2))
* length-4 list representing the status of the connection to the neighbor to the north, west, south east (e.g. [-1, 0, 2, 1] means we don't know if we're connected to the northern neighbor, we're not connected to the western neighbor, we're connected to the southern neighbor but it's currently blocked, and we're connected to the eastern neighbor and it's unblocked; we have consts `UNKNOWN`, `ABSENT`, `PRESENT`, `BLOCKED` to use in place of the integers)
* boolean flag: if `True`, this intersection is blocked; if `False`, it's accessible

## `Map`

### Attributes
* list of `Intersections`

## Map Visualization

The map class contains a function `visualize()` which generates a matplotlib plot of the map object. Various functions in the `EEBot` class contain an optional parameter `visualize` that, when set to `True`, allows the function to update the currently active plot of the bot's map as new information is collected on the map. Here's an example:

![](https://github.com/mmuldo/me129/blob/main/maps/example-visualization.png)

### Key
* dots: intersections
    * black: accessible
    * red: blocked
* lines: streets
    * gray: unknown
    * absent: absent
    * black: present (accessible)
    * red: present (blocked)
