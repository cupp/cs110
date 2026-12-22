# Robot reference (CS 110, `pp1` library)

A robot in a rectangular room. It can move, turn, look ahead, and paint. North is up; from east, a right turn
faces south. Attributes take no parentheses.

| You write | What it does |
|----------------------------------|------------------------------------------------------------------|
| `Robot(width, height, start=(x, y))` | An empty room (sizes 1 to 30), the robot facing east at column x, row y; without start, at the top left. |
| **Acts** | |
| `robot.move()` | Move one square forward. Moving into a wall or edge crashes the robot. |
| `robot.turn_left()` | Turn 90 degrees to the left, staying on the same square. |
| `robot.turn_right()` | Turn 90 degrees to the right, staying on the same square. |
| `robot.paint(color)` | Paint the robot's square. |
| `robot.erase()` | Remove the paint from the robot's square. |
| **Answers** | |
| `robot.front_is_clear()` | True if the robot can move forward (no wall or edge ahead). |
| `robot.color_here()` | The color painted on the robot's square, or None if it isn't painted. |
| `robot.color_at(x, y)` | The color painted at column x, row y, or None. |
| `robot.is_wall(x, y)` | True if column x, row y is a wall. |
| **Attributes** | |
| `robot.x` | The robot's column (0 at the left). |
| `robot.y` | The robot's row (0 at the top). |
| `robot.facing` | 'north', 'east', 'south', or 'west'. |
| `robot.width` | How many columns the room has: x goes from 0 to width&nbsp;-&nbsp;1. |
| `robot.height` | How many rows the room has: y goes from 0 to height&nbsp;-&nbsp;1. |

**Maps.** `Robot(world=map)` makes a room from a triple-quoted string, one
character per square: `.` floor; `#` wall; `> < ^ v` the robot, facing east, west, north, or south; `r g b y o p` a square already painted red, green, blue, gold, orange, purple. The room on the left, after `move()`,
`turn_right()` and `paint("red")`, prints as on the right (`print(robot)`
capitalizes paint):

```
> . # .        . v # .
. . # .        . . # .
. . . g        . . . G
```

**Crashes.** A move into a wall or edge stops the cell with a `RobotCrash`,
and the replay marks the spot with a red X. Paint colors are the Grid's.
