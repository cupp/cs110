# CS 110 Lesson 11 handout: while loops

Short lectures, alternating with work in pairs, as in Lessons 1 to 10.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson11-while.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**
- **A cell that never finishes** (its play button keeps spinning): choose **Runtime > Interrupt execution**, then fix the loop.

## Warm-up (on your own)

Without running it, what do the two `print` lines show?

```python
n = 1
while n < 100:
    n = n * 3
print(n)

count = 0
x = 40
while x > 1:
    x = x // 2
    count = count + 1
print(count, x)
```

______________________________________________

## while at a glance

```python
while condition:      # checked before every pass, including the first
    body              # runs while condition is True
```

| Pattern | Looks like |
|---|---|
| Count the passes | `count = 0` before; `count = count + 1` inside |
| Drive to the wall | `while robot.front_is_clear():` |
| The fencepost | the last square needs one more `paint` after the loop |
| Stop at a sentinel, or the wall | `while robot.color_here() is None and robot.front_is_clear():` |

The body must change what the condition checks, or the loop never ends. Use `for` when you know how many passes; use `while` to repeat until something happens.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `doublings(start, goal)`. Double and count.
2. **Checkpoint 2:** `digit_count(n)`. Use `// 10`; 0 has one digit.
3. *Stretch A:* `collatz_steps(n)`. An `if` inside the loop.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `paint_row(robot, color)`. Both ends of the row.
2. **Checkpoint 4:** `steps_to_paint(robot)`. Two reasons to stop; then check which one.
3. *Stretch B:* `paint_room(robot, color)`. Use `paint_row`, row by row.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 5 is due **Sunday, February 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    n = 50
    count = 0
    while n > 5:
        n = n - 12
        count = count + 1
    print(count, n)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
