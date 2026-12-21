# CS 110 Lesson 15 handout: Review for Midterm 1

Today is review: predicting output first, then problems on the topics **you** choose. Midterm 1 is **Monday, February 22**, on paper, and covers Lessons 1 to 14 and Recitations 1 and 2.

## How today works

- **Work in pairs on one computer.** Swap driver and navigator when the second lecture starts.
- **Use the notebook.** Open `cs110-lesson15-review.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Keep the notebook.** It's a study guide for the midterm: Part 1 has hidden answers, Part 2 has tests, and Part 3 is a checklist of mistakes.

## Warm-up (on your own)

```python
def half(n: int) -> int:
    """Return half of n, rounded down (a first try)."""
    print(n // 2)


x = half(9)
print(x)
```

What does this print? ______________________

## Practice A: predict the output (Part 1)

Write a prediction for **all ten** cells before you run any. For question 4, sketch the grid and mark the red pixels. Then run them all and circle the numbers that surprised you.

| # | Topic | Your prediction | Surprised? |
|---|---|---|---|
| 1 | Arithmetic and types | | |
| 2 | Strings | | |
| 3 | Loops and `range` | | |
| 4 | A picture on a Grid | | |
| 5 | A Robot | | |
| 6 | `return` vs. `print` | | |
| 7 | Decisions | | |
| 8 | Lists change | | |
| 9 | `while True` and `break` | | |
| 10 | Splitting a line | | |

Question 4's grid (4 columns, 3 rows):

```
.  .  .  .
.  .  .  .
.  .  .  .
```

## Practice B: one problem per topic (Part 2; swap roles first)

Pick the **two topics you feel least sure about** and do them first. My two topics: ______ and ______

| Topic | Lessons | Problem |
|---|---|---|
| A. Strings and `for` loops | 4, 5 | `count_doubles` |
| B. Functions that draw | 6, R1 | `draw_border` |
| C. Decisions and boundaries | 8, 9 | `parking_fee` |
| D. Lists | 10 | `differences` |
| E. `while` loops and the Robot | 11 | `count_painted` |
| F. Files and loop patterns | 12 to 14, R2 | `days_to_reach` |

**Starting a problem you've never seen:** (1) work one example by hand; (2) name the pattern; (3) write the plan as comments; (4) run the tests, and when one fails, work that test by hand.

## Before you leave

- Put both partners' names in the notebook's first cell, and submit it by the end of the day.
- Work Set 6 is due **Sunday, February 21, 11:59 pm**.
- Read Part 3 (the unit's most common mistakes) before Monday.

## Exit ticket

Name: ______________________

1. Which topic do you feel least ready for on the midterm? What would help you most with it?

    ______________________________________________

2. What was least clear today?

    ______________________________________________
