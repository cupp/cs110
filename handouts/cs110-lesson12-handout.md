# CS 110 Lesson 12 handout: Loop patterns

Short lectures, alternating with work in pairs, as in Lessons 1 to 11.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson12-patterns.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
steps = [4200, 8100, 10500, 7300, 12000, 9900, 4000]
count = 0
total = 0
for s in steps:
    if s >= 8000:
        count = count + 1
    total = total + s
print(count, total, total / len(steps))
```

______________________________________________

## The four patterns

| Pattern | The question | Before the loop | Inside the loop | After the loop |
|---|---|---|---|---|
| Count | How many? | `count = 0` | `if ...: count = count + 1` | `return count` |
| Sum | What total? | `total = 0` | `total = total + x` | `return total` |
| Search | Which is first? | | `if ...: return i` | `return -1` |
| Best so far | Which is largest? | `best = values[0]` | `if x > best: best = x` | `return best` |

Today, write the loops yourself: no `sum`, `max`, `min`, `index`, `sort` or `sorted` in the checkpoints that say so.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `count_goal_days(steps, goal)`. "At least" is `>=`.
2. **Checkpoint 2:** `average(values)`. An empty list gives `0.0`.
3. *Stretch A:* `count_above_average(values)`. Call `average`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `first_goal_day(steps, goal)`. $-1$ if no day reaches the goal.
2. **Checkpoint 4:** `coldest_day(temps)`. Remember an index; a tie gives the first day.
3. *Stretch B:* `second_largest(values)`. Two best-so-far variables.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 5 is due **Sunday, February 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    temps = [6, 2, 9, 2, 7]
    best = 0
    for i in range(len(temps)):
        if temps[i] <= temps[best]:
            best = i
    print(best, temps[best])
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
