# CS 110 Lesson 13 handout: The longest run, and break

Short lectures, alternating with work in pairs, as in Lessons 1 to 12.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson13-runs.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
steps = [12000, 11000, 3000, 10000, 10500, 13000, 900]
goal = 10000
current = 0
best = 0
for s in steps:
    if s >= goal:
        current = current + 1
        if current > best:
            best = current
    else:
        current = 0
print(current, best)
```

______________________________________________

## At a glance

| Pattern | Before the loop | Inside the loop |
|---|---|---|
| Current and best | `current = 0`, `best = 0` | grow `current` and update `best`, or reset `current` |
| Compare with the day before | | `for i in range(1, len(steps)):` and `steps[i - 1]` |
| Search with `break` | `answer = -1` | `answer = i` then `break`; `return answer` after the loop |

`break` leaves the loop it's in, and only that one. `return` leaves the whole function. Use `break` when there's work to do after the loop.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `longest_goal_streak(steps, goal)`. Update `best` as the run grows.
2. **Checkpoint 2:** `longest_improving_streak(steps)`. A new run starts at 1.
3. *Stretch A:* `streak_start(steps, goal)`. Where does the longest run start?

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `first_day_over(steps, limit)`. `break`, and one `return`.
2. **Checkpoint 4:** `average_until_rest(steps, rest)`. Check and `break` before adding.
3. *Stretch B:* `first_streak(steps, goal, k)`. Current, plus `break`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 5 is due **Sunday, February 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    total = 0
    for x in [4, 7, 2, 9, 3]:
        if x > 8:
            break
        total = total + x
    print(total, x)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
