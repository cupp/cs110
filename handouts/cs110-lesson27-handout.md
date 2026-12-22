# CS 110 Lesson 27 handout: Review for Midterm 2

Midterm 2 is **Thursday, April 1**, on paper, with **no notes**. It covers Lessons 16 to 26 and Recitation 3.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson27-review.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** In Part 1, write all ten predictions before you run any cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What does this print?

```python
def add_zero(values: list[int]) -> None:
    """Add 0 to the end of values."""
    values.append(0)


nums = [5, 1]
same = nums
copy = list(nums)
add_zero(same)
result = nums.sort()
print(nums, copy, result)
```

______________________________________________

## What the midterm asks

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
| A. Tuples and dictionaries | 16, 17 | `most_common` |
| B. Grouping | 18 | `group_by_length` |
| C. Lists and functions | 19 | `remove_below` |
| D. Random and simulation | 20, 21, R3 | `fraction_doubles` |
| E. Nested loops on a Grid | 24 | `draw_triangle` |
| F. Pairs | 25, 26 | `count_close_pairs` |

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

1. Which topic do you feel least ready for on the midterm? What would help you most with it?

    ______________________________________________

2. What was least clear today?

    ______________________________________________
