# CS 110 Recitation 2: Rainfall analysis

Tue Feb 16, 2027

Today is a working session, not a lecture. You and a partner solve one problem in three checkpoints: read a month of rainfall from a file (Lesson 14), chart it on a Grid (Recitation 1), and answer three questions with the loop patterns (Lessons 12 and 13). It's good practice for Midterm 1 on Monday.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint, catches mistakes, and suggests the next step. **Swap roles every 10 minutes**, when the instructor calls time.
- **Plan before you code.** Write each function's plan as `#` comments first. The instructor checks your plan before you type code.
- **Use your own copy.** Open `cs110-rec02-rainfall.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first. It downloads `rainfall.csv`.
- **Re-run after every change**: the function's cell, then its test cell. A checkpoint is done when all of its tests pass.
- **When you're stuck:** open the hint, try a smaller example by hand, then ask a pair that has finished that checkpoint. Still stuck? Put your hand up and keep working.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own, then with your partner)

What does this print?

```python
line = "2027-02-03,0.25\n"
parts = line.strip().split(",")
amount = float(parts[1])
print(parts[1] * 2, amount * 2, amount == 0)
```

My prediction: ______________________

## The problem

`rainfall.csv` holds February's rainfall in inches: a header, then one line per day.

```
date,inches
2027-02-01,0.00
2027-02-02,0.12
2027-02-03,0.45
```

A **dry day** has no rain: 0. The week `[0.0, 0.0, 0.3, 0.0, 0.0, 0.0, 1.2]` has 5 dry days, first rained on day 2 (counting from 0), and its longest run of dry days in a row is 3.

### Checkpoint 1: `read_rainfall(filename)`

Return the amounts as a list of floats, skipping the header and any blank lines. Then run the chart cells: the notebook gives you Recitation 1's `draw_bar`.

| Call | Returns |
|---|---|
| `read_rainfall("rainfall.csv")` | `[0.0, 0.12, 0.45, 0.0, ...]` (28 days) |

### Checkpoint 2: `count_dry_days(rain)` and `first_rainy_day(rain)`

| Call | Returns |
|---|---|
| `count_dry_days([0.0, 0.2, 0.0, 0.0])` | `3` |
| `first_rainy_day([0.0, 0.0, 0.5, 0.0])` | `2` |
| `first_rainy_day([0.0, 0.0])` | `-1` |

Use `return` or `break` in `first_rainy_day`, and be ready to say why.

### Checkpoint 3: `longest_dry_streak(rain)`

| Call | Returns |
|---|---|
| `longest_dry_streak([0.0, 0.0, 0.3, 0.0, 0.0, 0.0, 1.2])` | `3` |
| `longest_dry_streak([0.4, 0.1])` | `0` |
| `longest_dry_streak([0.0, 0.0, 0.0])` | `3` |

Before you code, trace the first example by hand. What do you need to remember from day to day?

Check all three answers on your chart: count the gaps, find the first bar, find the widest gap.

## Extension (if you finish early)

`mark_dry_run(grid, rain, color)`: color the bottom row under the longest dry run (the earlier one, if two tie), then mark February's on your chart in `"orange"`.

## Before you leave

1. Put both partners' names in the notebook's first cell.
2. Choose **Runtime > Restart session and run all** to check that everything runs from the top.
3. Download the notebook (**File > Download > Download .ipynb**) and submit it, whichever checkpoint you reached. You get credit for working the whole session.
4. Be ready to show your `first_rainy_day`: a few pairs will be asked to.
5. Work Set 6 is due **Sunday, February 21, 11:59 pm**. Midterm 1 is **Monday, February 22**.

## Exit question

Name: ______________________

In one sentence: did your `first_rainy_day` use `return` or `break`, and when would the other be the better choice?

______________________________________________
