# CS 110 Lesson 6 handout: Defining functions

Short lectures, alternating with work in pairs, as in Lessons 1 to 5.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson06-functions.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does this print?

```python
def greet(name: str) -> None:
    """Print a greeting for name."""
    print("Hello,", name)


print("start")
greet("Ada")
greet("Grace")
```

______________________________________________

## The parts of a function

```python
def draw_dot(grid: Grid, x: int, y: int) -> None:
    """Light the pixel at (x, y) of grid in gold."""
    grid.set_pixel(x, y, "gold")


draw_dot(small, 3, 2)
```

- **Header:** `def`, the name, the **parameters** with their **type hints**, `-> None`, and a colon.
- **Docstring:** one sentence in triple quotes saying what the function does.
- **Body:** indented. It runs only when the function is **called**.
- **Call:** `draw_dot(small, 3, 2)`. The **arguments** go to the parameters in order: `grid` is `small`, `x` is 3, `y` is 2.

Inside a function, use its parameters (`grid`, `grid.width`), not numbers or a grid made somewhere else.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `draw_row(grid, y, color)`. The header is given; write the body.
2. **Checkpoint 2:** `draw_column(grid, x, color)`, then `draw_frame(grid, color)`, which calls `draw_row` and `draw_column`.
3. *Stretch A:* `draw_stripes(grid, color1, color2)`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

A robot passed to a function is the same robot, not a copy: what the function does to it stays done.

1. **Checkpoint 3:** `paint_line(robot, length, color)`. How many moves are in a line of 4 squares?
2. **Checkpoint 4:** `paint_square(robot, size, color)`, from four calls to `paint_line`. Walk a square with your finger first.
3. *Stretch B:* `paint_rectangle(robot, width, height, color)`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 3 is due **Sunday, January 31, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def step(robot: Robot, n: int) -> None:
        """Move robot n squares forward."""
        for i in range(n):
            robot.move()
        print("moved", n)


    r = Robot(6, 4)
    r.turn_right()
    step(r, 2)
    r.turn_left()
    step(r, 3)
    print(r.x, r.y)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
