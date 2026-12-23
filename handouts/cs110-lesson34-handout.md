# CS 110 Lesson 34 handout: Final review 1: Lessons 24 to 33

The final exam is on **Thursday, April 29, 2027, at 10:30 AM** (2 hours), on paper, with **no notes**. It covers the whole course and is **weighted toward Lessons 24 to 33**, which today reviews. Lesson 35 reviews Lessons 1 to 23.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson34-review.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** In Part 1, write all ten predictions before you run any cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What does this print?

```python
a = [[0] * 3] * 2
b = [[0] * 3 for r in range(2)]
a[0][1] = 5
b[0][1] = 5
print(a[1], b[1])
```

______________________________________________

## What the final asks

- Predict what short code prints, including code that draws on a Grid or drives a Robot, shown as a picture.
- Trace loops, and count how many times a statement runs.
- Write short functions.

Part 1 of the notebook practices the first two; Part 2 practices the third; Part 3 lists the mistakes to watch for.

## Practice A (after the first lecture): Part 1

Predict all ten, then run them. Mark the ones that surprised you: those are what to review.

## Practice B (after the second lecture; swap roles first): Part 2

Circle the **two topics you feel least sure about**, and do those first.

| Topic | Lessons | Problem |
|---|---|---|
| A. Nested loops on a Grid | 24 | `draw_graph_paper` |
| B. Every pair, stopping early | 25, 26 | `has_pair_sum` |
| C. Rows of a table | 28, 29 | `best_row` |
| D. Neighbors and bounds | 31, R4 | `is_peak` |
| E. Pictures | 30, 32 | `crop` |
| F. Nested data | 33 | `words_on_line` |

**Starting a problem you've never seen:**

1. Work one example by hand, and notice what you keep track of.
2. Name the pattern.
3. Write the plan as comments, then the code.
4. Run the tests; when one fails, work that test by hand.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing every problem.
- Keep the notebook: it's your study guide.

## Exit ticket

Name: ______________________

1. Which topic from Lessons 24 to 33 do you feel least ready for on the final? What would help you most with it?

    ______________________________________________

2. What was least clear today?

    ______________________________________________
