# CS 110 Lesson 30 handout: Nested comprehensions

Short lectures, alternating with work in pairs, as in Lessons 1 to 29.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson30-nested-comprehensions.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What are `a`, `b` and `d`? How many rows and columns does each have?

```python
a = [[r for c in range(3)] for r in range(2)]
b = [[c for c in range(3)] for r in range(2)]
d = [[r + c for c in range(2)] for r in range(3)]
```

______________________________________________

## At a glance

```python
table = [[expression for c in range(cols)] for r in range(rows)]
```

- The **inner** comprehension makes one row: its `range` is the number of columns.
- The **last** `for` makes the rows: its `range` is the number of rows.
- The inner comprehension runs again for each row, so every row is its own list.
- `[[0] * cols] * rows` repeats **one** row: change one cell, and every row shows it. Use a comprehension instead: `[[0] * cols for r in range(rows)]`.
- The last `for` can loop over a list: `[[color for c in range(width)] for color in colors]`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `make_table(rows, cols, value)`. Lesson 28's, in one line.
2. **Checkpoint 2:** `numbered(rows, cols)`. What number starts row `r`?
3. *Stretch A:* `triangle_rows(n)`. The inner `range` depends on the row.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `stripes(colors, width)`. One row per color.
2. **Checkpoint 4:** `transpose(table)`. One new row per column.
3. *Stretch B:* `grid_to_table(grid)`. `grid.rows()`, by hand.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 10 is due **Sunday, April 11, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    t = [[r * c for c in range(3)] for r in range(3)]
    u = [[0] * 2] * 2
    u[1][0] = 5
    print(t[2], u)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
