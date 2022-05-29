All test functions can be found in `tests.py`. They are currently all called in `move_bot.py`.

## Naming

### Classes

All classes are called `Test{function name}` to indicate what is being tested in that class.

### Static Functions

The first static functions of each test class is called `base_test` and is for easily creating a new test. For examples, see that other static functions. The other static functions are the actual tests are named `{map}_{starting intersection}_{starting heading}_{other arguments/funtionality}`. They also have descriptions in their docstrings.

## Examples

Here's how to test `goto(dest)` using `TestGoto.l2_origin_S_30()`:

The name indicates that the bot is meant to be placed on the level 2 map at (0, 0) facing south and that the test function will try to send the bot to (3, 0). 

So, for each of the following steps, run `TestGoto.l2_origin_S_30()`:

1. no obstacles on map: bot should go (0,0), (1,0), (2,0), (2,1), (3,1), (3,0)
2. obstacle blocking the street connecting (1,0) and (2,0): bot should go (0,0), (1,0), (1,1), (1,1), (2,2), (2,1), (3,1), (3,0)
3. obstacle blocking the street connecting (1,0) and (2,0) and the street connecting (2,1) and (3,1): bot should go (0,0), (1,0), (1,1), (1,1), (2,2), (2,1), (2,2), (3,2), (3,1), (3,0)
4. obstacle blocking (2,0): bot should go (0,0), (1,0), (1,1), (1,1), (2,2), (2,1), (3,1), (3,0)
5. obstacle blocking (2,0) and the street connecting (2,1) and (3,1): bot should go (0,0), (1,0), (1,1), (1,1), (2,2), (2,1), (2,2), (3,2), (3,1), (3,0)
6. obstacle blocking (1,0): bot should give up immediately

As the bot is running, you should see the visualization of the map be continually updated in an matplotlib image.