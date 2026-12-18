# CS 110 Lesson 3 handout: Objects you can see

Short lectures, alternating with work in pairs, as in Lessons 1 and 2.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson03-objects.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does each `print` show?

```python
grid = Grid(8, 6)
print(grid.width, grid.height)
grid.set_pixel(2, 1, "red")
print(grid.get_pixel(2, 1))
print(grid.get_pixel(0, 0))
```

______________________________________________

## Words for today

| Word | Example | Meaning |
|---|---|---|
| object | `Grid(8, 6)` | a value with its own data and actions |
| method | `grid.set_pixel(2, 1, "red")` | an action you ask an object to do: dot, name, parentheses |
| attribute | `grid.width` | a value an object holds: dot, name, no parentheses |

## Practice A (after the first lecture)

1. **Checkpoint 1:** light the four corners of a grid, found with `frame.width` and `frame.height`. What is the x of the right-hand column?
2. **Checkpoint 2:** a target: fill the grid, then a gold center with four red neighbors. Which comes first, the fill or the drawing?
3. *Stretch A:* swap the colors of two pixels, reading them with `get_pixel`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

A robot starts at `(0, 0)`, the top-left square, facing east. North is up the screen.

1. **Checkpoint 3:** drive the courier to `(4, 2)`, painting two squares. Write the route as a comment first.
2. **Checkpoint 4:** drive the rover around a wall to the green square, then make `report` from `rover.x`, `rover.y` and `rover.facing`.
3. *Stretch B:* copy the paint in a robot's room onto a Grid, using `color_at`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 1 is due **Sunday, January 17, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    robot = Robot(5, 5)
    robot.move()
    robot.turn_right()
    robot.move()
    robot.turn_left
    robot.move()
    print(robot.x, robot.y, robot.facing)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
