# CS 110 Lesson 8 handout: Decisions

Short lectures, alternating with work in pairs, as in Lessons 1 to 7.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson08-decisions.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does this print?

```python
temp = 72
print(temp > 70, temp == 70, temp != 70)
if temp >= 80:
    print("hot")
elif temp >= 60:
    print("nice")
else:
    print("cold")
print("done")
```

______________________________________________

## Comparisons and chains

| Write | Means |
|---|---|
| `==`, `!=` | equal, not equal (`=` stores a value) |
| `<`, `<=`, `>`, `>=` | less than, at most, more than, at least |
| `a and b`, `a or b`, `not a` | both; at least one; the opposite |

In an `if`/`elif`/`else` chain, only the **first** branch whose test is `True` runs. Put the highest cutoff first.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `grade(score)`. 90 is an A; 89 is a B.
2. **Checkpoint 2:** `is_leap(year)`. 2000 is a leap year; 1900 isn't.
3. *Stretch A:* `fizzbuzz(n)`. Which test goes first?

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

Sense, then act: `if robot.front_is_clear():`, `if robot.color_here() == "red":`, `if robot.color_here() is None:`.

1. **Checkpoint 3:** `safe_steps(robot, steps)`. Never crash.
2. **Checkpoint 4:** `fill_gaps(robot, length, color)`. Paint only unpainted squares.
3. *Stretch B:* `bounce(robot, steps)`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 4 is due **Sunday, February 7, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def sign(n: int) -> str:
        """Return the sign of n as a word."""
        if n > 0:
            return "positive"
        elif n < 0:
            return "negative"
        return "zero"


    print(sign(-3), sign(0), sign(5) == "positive")
    print(3 < 5 and 5 < 4, not 3 == 4)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
