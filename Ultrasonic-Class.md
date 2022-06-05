The Ultrasonic class is used to measure the distance to objects in front of the robot.

## `Ultrasonic`
- rising, falling, trigger
### Attributes
* tuple representing the integer coordinates (e.g. (3, 2))
* length-4 list representing the status of the connection to the neighbor to the north, west, south east (e.g. [-1, 0, 2, 1] means we don't know if we're connected to the northern neighbor, we're not connected to the western neighbor, we're connected to the southern neighbor but it's currently blocked, and we're connected to the eastern neighbor and it's unblocked; we have consts `UNKNOWN`, `ABSENT`, `PRESENT`, `BLOCKED` to use in place of the integers)
* boolean flag: if `True`, this intersection is blocked; if `False`, it's accessible

