# CS 110 Recitation 1: Bar charts on the Grid

Thu Jan 28, 2027

Today is a working session, not a lecture. You and a partner solve one problem in three checkpoints, using functions that draw (Lesson 6) and a function that returns a value (Lesson 7).

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint, catches mistakes, and suggests the next step. **Swap roles every 10 minutes**, when the instructor calls time.
- **Plan before you code.** Write each function's plan as `#` comments first. The instructor checks your plan before you type code.
- **Use your own copy.** Open `cs110-rec01-bar-charts.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Re-run after every change**: the function's cell, then its test cell. A checkpoint is done when all of its tests pass.
- **When you're stuck:** open the hint, try a smaller example by hand, then ask a pair that has finished that checkpoint. Still stuck? Put your hand up and keep working.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own, then with your partner)

A **list** holds values in order, in square brackets. Like a string, it has `len`, and its items are numbered from 0. What does this print?

```python
heights = [3, 1, 4]
total = 0
for i in range(len(heights)):
    total = total + heights[i] * (i + 1)
print(len(heights), heights[2], total)
```

My prediction: ______________________

## The problem

A fitness tracker counted a week of steps:

```python
WEEK = [8400, 10200, 6300, 12000, 9100, 4500, 11000]
```

Draw it on a `Grid(7, 10)`: one column per day, each bar growing **up from the bottom row**, and the 12000-step day filling all 10 rows. Remember that `y = 0` is the **top** row.

### Checkpoint 1: `draw_bar(grid, x, height, color)`

Color the bottom `height` pixels of column `x`.

| Call, on a 10-row grid | Colors |
|---|---|
| `draw_bar(grid, 2, 4, "skyblue")` | column 2, rows 6 to 9 |
| `draw_bar(grid, 3, 0, "green")` | nothing |

### Checkpoint 2: `draw_chart(grid, heights, color)`

One bar per item of `heights`, the first in column 0. Call `draw_bar`.

| Call | Colors |
|---|---|
| `draw_chart(Grid(3, 4), [1, 0, 4], "lime")` | 1 pixel in column 0, none in column 1, all of column 2 |

### Checkpoint 3: `bar_height(value, top, rows)` and `draw_week(grid, steps, top, color)`

`bar_height` returns how many of `rows` the value fills when `top` fills them all, rounded down with `//`. `draw_week` draws the scaled chart, calling `bar_height` and `draw_bar`.

| Call | Returns |
|---|---|
| `bar_height(8400, 12000, 10)` | `7` |
| `bar_height(12000, 12000, 10)` | `10` |
| `bar_height(4500, 12000, 10)` | `3` |

Before you code: what is `8400 // 12000`?

## Extension (if you finish early)

`draw_goal_week(grid, steps, top, goal, color, over_color)`: like `draw_week`, but the part of each bar above the goal's height is `over_color`. `min(a, b)` returns the smaller of two numbers.

## Before you leave

1. Put both partners' names in the notebook's first cell.
2. Choose **Runtime > Restart session and run all** to check that everything runs from the top.
3. Download the notebook (**File > Download > Download .ipynb**) and submit it, whichever checkpoint you reached. You get credit for working the whole session.
4. Be ready to show your `draw_week`: a few pairs will be asked to.
5. Work Set 3 is due **Sunday, January 31, 11:59 pm**.

## Exit question

Name: ______________________

In one sentence: why does `bar_height` multiply before it divides?

______________________________________________
