The class basically built towards this one final goal of having our bot start at in intersection in an unknown map and find a specified intersection. The big twist is that obstacles can appear and disappear mid-drive, blocking intersections and streets connecting intersections. Here's a summary of how we accomplished this task:

## `EEBot` class

This class contains all the logic for the bot. Some crucial attributes include
* `pigpio.pi()` instance
* `Map` object
* current `Intersection` object
* current heading
* list of intersections to come back to (because we need to explore them more)
* LED detector pins
* `Ultrasonic` object (contains logic for ultrasonic sensors)

What follows is the function structure of a `EEBot` object.

## `find(dest)`

This is the magnum opus. It sends the bot to go find the specified destination intersection on a map that may or may not be fully explored and could potentially have disappearing and reappearing obstacles. The algorithm (aside from dealing with obstacles) is a modified version of dijkstra in which each time we arrive at a new intersection, we don't completely scan it; instead, we partially scan it (to reduce the amount of turning we do) and the queue it up in the `come_back` list. However, while completing this algorithm, the bot also scans for obstacles to see if there are new blocked paths or new better ways to arrive at `dest`. Component functions are:

### `goto(dest)`

Sends the bot to go drive to `dest` using the known shortest path in the map. While driving, the bot will scan intersections/streets and upon seeing that things become blocked/unblocked it will recalculate the best path and use that. If there's no way to get to `dest` (i.e. it's disconnected from the map due to blockage) the bot will give up. Component functions are:

#### `bot.map.shortest_route(src, dest)`

This is a `Map` class object function that calculates (using dijkstra) the shortest sequence of intersections in the map to get from `src` to `dest`.

#### `map.route_to_directions(route)`

This is a utility function in `map.py` that converts a sequence of intersections to a sequence of turns (i.e. directions) to take.

#### `follow_directions(directions)`

Takes a list of turns (forward, left, backwards, right; encoded as `int`s) and feeds it to the bot one at a time. The bot will take the turn, then go straight the the next intersection, and repeat until there is nothing left to do. If the bot gains new information on the map while following directions, it will abort the current task and tell its caller to give it better directions based on the newly supplied information. Component functions are

##### `turn(direction)`

Spins the bot such that it turns in the specified direcition (forward, left, backwards, right; encoded as `int`s). The bot makes ultrasonic scans prior to and after completing the turn to collect information on obstacles.

##### `next_intersection()`

Starting at the current intersection, sends bot to drive forwards to next intersection. While driving, continually makes ultrasonic scans forwards, and if an object suddenly appears, it turns around and goes back to the intersection it came from.

### `partial_scan(check_right)`

Scans forwards, to the left/right, and backwards for streets/obstacles, leaving the right/left unchecked.