# CS 110 Lesson 28 handout: Two-dimensional lists

Short lectures, alternating with work in pairs, as in Lessons 1 to 27.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson28-tables.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

`steps` has one row per person and one column per day, Monday to Sunday:

```python
steps = [
    [8200, 10400, 9100, 12000, 7600, 15300, 11000],    # Ana
    [5000, 6200, 7100, 4800, 9900, 3000, 6600],        # Ben
    [12100, 11800, 13400, 10900, 12500, 14000, 9800],  # Cy
]
```

What do these print?

```python
print(steps[1])
print(steps[1][3])
print(steps[2][-1])
print(len(steps), len(steps[0]))
```

______________________________________________

## At a glance

| You want | Write |
|---|---|
| Row `r`, column `c` of a table | `table[r][c]`: **row first** |
| The number of rows; of columns | `len(table)`; `len(table[0])` |
| The pixel in column `x`, row `y` | `grid.set_pixel(x, y, ...)`: **column first**, which matches `table[y][x]` |
| A new table | a **new** `row = []` on each pass of the outer loop, appended after the inner loop |
| By columns | `for c in range(len(table[0])):` outside, `for r in range(len(table)):` inside |

**Where the total goes:** set before both loops, it collects over the whole table. Set inside the outer loop, before the inner loop, it starts fresh for each row or column.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `make_table(rows, cols, value)`. Every row its own list.
2. **Checkpoint 2:** `draw_table(grid, colors)`. Row first in the table, column first on the Grid.
3. *Stretch A:* `count_value(table, value)`. Rows of different lengths.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `row_totals(table)`. Loops, not `sum()`.
2. **Checkpoint 4:** `column_totals(table)`. Columns outside.
3. *Stretch B:* `best_day(table)`. Call `column_totals`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 10 is due **Sunday, April 11, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    table = [[1, 2, 3],
             [4, 5, 6]]
    total = 0
    for c in range(len(table[0])):
        total = 0
        for r in range(len(table)):
            total = total + table[r][c]
    print(total, len(table), table[1][0])
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
