# CS 110 Recitation 3 handout: The random-walk robot

A working session: you and a partner solve one problem in three checkpoints.

## How today works

- **Pairs, one computer.** The driver types; the navigator reads the checkpoint, catches mistakes and suggests the next step. **Swap roles every 10 minutes**, when the instructor calls time.
- **Plan before you code.** Write each function's plan as `#` comments first. The instructor checks your plan before you type code.
- **Use your own copy of the notebook.** Open `cs110-rec03-random-walk.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Re-run after every change**, the function's cell and then its test cell. **Don't edit the setup cell or the test cells.**
- **A cell that runs and runs?** **Runtime > Interrupt execution**, then trace a few steps by hand.

## Warm-up (on your own, then with your partner)

Without running it, what does the `print` line show?

```python
robot = Robot(5, 3, start=(2, 1))
robot.turn_right()
robot.move()
print(robot.x, robot.y, robot.facing, robot.y == robot.height - 1)
```

______________________________________________

## The problem

A robot starts in the middle of an empty room, such as square (4, 4) of a 9 by 9 room. Each **step**: turn right a random number of times from 0 to 3, then move one square. The walk ends when the robot stands on an **edge square**, in the first or last column or row. **How many steps does a walk take, on average?**

| You write | It does |
|---|---|
| `Robot(9, 9, start=(4, 4))` | a 9 by 9 room, the robot at column 4, row 4, facing east |
| `Robot(..., show=False)` | the same, with no picture (for simulations) |
| `random.randint(0, 3)` | a whole number from 0 to 3, both ends included |
| `robot.width - 1`, `robot.height - 1` | the last column, the last row |

## The checkpoints

1. **Checkpoint 1:** `random_step(robot)`. 0 to 3 right turns, then one move.
2. **Checkpoint 2 (swap roles):** `at_edge(robot)` and `walk_to_wall(robot)`, which returns the number of steps. Then watch a whole walk.
3. **Checkpoint 3 (swap roles):** `average_steps(width, height, trials)`. A new robot for each trial, in the middle, with `show=False`. Then run the table of averages.
4. *Extension:* `squares_visited(robot)`. A set of `(x, y)` squares.

My guess for a 9 by 9 room, before Checkpoint 3: __________ steps

What the table says: __________ steps

## Before you leave

1. Put both partners' names in the first cell.
2. Choose **Runtime > Restart session and run all**.
3. Submit `cs110-rec03-random-walk.ipynb` in Canvas (**File > Download > Download .ipynb**), whichever checkpoint you reached. You get credit for working the whole session, not for finishing.

## Exit question

Name: ______________________

The center of a 17 by 17 room is twice as far from the edge as the center of a 9 by 9 room. About how many steps would you guess a walk takes there, and why?

______________________________________________

______________________________________________
