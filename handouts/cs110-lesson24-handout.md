# CS 110 Lesson 24 handout: Nested loops you can see

Short lectures, alternating with work in pairs, as in Lessons 1 to 23.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson24-nested.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

A 5 by 4 grid is filled row by row. Which pixel lights up **7th**?

```python
grid = Grid(5, 4, delay=0.08)
for y in range(grid.height):
    for x in range(grid.width):
        grid.set_pixel(x, y, "orange")
```

______________________________________________

## At a glance

| You write | It does |
|---|---|
| `for y in range(grid.height):` then `for x in range(grid.width):` inside | every pixel, row by row |
| an `if` inside both loops | some pixels and not others, chosen by `x` and `y` |
| `for x in range(y + 1):` as the inner loop | a triangle: row `y` gets `y + 1` pixels |
| `picture[y][x]` | the character in row `y`, column `x` of a list of strings |

The inner body runs (outer count) times (inner count) times. The outer variable changes slowly, the inner one fast. Something that happens once per pass of the outer loop, like a robot's turn, goes in the outer loop.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `checkerboard(grid, color1, color2)`. Look at `x + y`.
2. **Checkpoint 2:** `draw_frame(grid, color, thickness)`. When is a pixel inside?
3. *Stretch A:* `staircase(grid, color)`. The inner range depends on `y`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `draw_picture(grid, picture, colors)`. Then change the picture.
2. **Checkpoint 4:** `walk_square(robot, size, color)`. Four sides; how many moves each?
3. *Stretch B:* `count_color(grid, color)`. Where does the counter start?

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 9 is due **Sunday, March 28, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    count = 0
    for i in range(3):
        for j in range(i, 4):
            count = count + 1
    print(count, i, j)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
