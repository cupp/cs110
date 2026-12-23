# CS 110 Lesson 35 handout: Final review 2: Lessons 1 to 23, and what comes next

The final exam is on **Thursday, April 29, 2027, at 10:30 AM** (2 hours), on paper, with **no notes**. It covers the whole course and is weighted toward Lessons 24 to 33, which Lesson 34 reviewed. Today reviews **Lessons 1 to 23**, then looks ahead to CS 111.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads aloud, catches mistakes, and suggests the next step. **Swap roles before Part 2.**
- **Use your own copy of the notebook.** Open `cs110-lesson35-review.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** In Part 1, write all eight predictions before you run any cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What does this print?

```python
def add_one(nums: list[int]) -> None:
    """Add 1 to every number in nums."""
    for i in range(len(nums)):
        nums[i] = nums[i] + 1


a = [1, 2]
b = a
c = a[:]
add_one(b)
print(a, c)
```

______________________________________________

## What the final asks

- Predict what short code prints, including code that drives a Robot or draws on a Grid, shown as a picture.
- Trace loops, and count how many times a statement runs.
- Write short functions.

Part 1 of today's notebook practices the first two, Part 2 the third, and Part 3 lists the mistakes to watch for. Lesson 34's notebook does the same for Lessons 24 to 33.

## Practice A: Part 1

Predict all eight, then run them. Mark the ones that surprised you: those are what to review.

## Practice B (swap roles first): Part 2

Circle the **two topics you feel least sure about**, and do those first.

| Topic | Lessons | Problem |
|---|---|---|
| A. Strings | 5, 10 | `title_case` |
| B. Decisions and boundaries | 8, 9 | `letter_grade` |
| C. while loops | 11 | `collatz_steps` |
| D. Loop patterns | 12, 13 | `longest_word` |
| E. Tuples and dictionaries | 16, 17 | `top_scorer` |
| F. Lists and functions | 19 | `remove_duplicates` |

**Starting a problem you've never seen:**

1. Work one example by hand, and notice what you keep track of.
2. Name the pattern.
3. Write the plan as comments, then the code.
4. Run the tests; when one fails, work that test by hand.

## What comes in CS 111

- You've **used** objects all semester: the Grid and the Robot. In CS 111 you **write classes**, which bundle data with the functions that work on it. Part 4 shows Lesson 33's concordance as a class.
- **Recursion:** a function that calls itself on a smaller problem.
- **Searching and sorting:** linear and binary search again, then selection sort, insertion sort, quicksort and merge sort, and how many steps each takes.
- **Data structures:** stacks, queues, linked lists and binary search trees.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing every problem.
- Keep this notebook and Lesson 34's: together they're your study guide.

## Exit ticket

Name: ______________________

1. Which topic from the whole course do you feel least ready for on the final? What would help you most with it?

    ______________________________________________

2. What was least clear today?

    ______________________________________________
