# CS 110 Lesson 4 handout: Loops and range

Short lectures, alternating with work in pairs, as in Lessons 1 to 3.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson04-loops.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does this print?

```python
for i in range(4):
    print(i)
print("done")
```

______________________________________________

## The parts of a loop

```python
for x in range(5):      # header: ends with a colon
    print(x)            # body: indented; runs once for each x
print("after")          # not indented: runs once, after the loop
```

`range(5)` counts 0, 1, 2, 3, 4: it starts at 0 and stops **before** 5.

## Practice A (after the first lecture)

1. **Checkpoint 1:** light the middle row of a banner with one loop and one `set_pixel` call.
2. **Checkpoint 2:** the sweeper paints its whole row. A row of 7 squares has how many moves?
3. *Stretch A:* draw an X (both diagonals) in one loop.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

An **accumulator** starts before the loop, changes in the body, and is used after the loop.

1. **Checkpoint 3:** add up the odd numbers from 1 to `limit` with `range(1, limit + 1, 2)`.
2. **Checkpoint 4:** build the text `"5 4 3 2 1 liftoff"` with a loop that counts down.
3. *Stretch B:* dotted rows, with a `range` that counts by 2.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 2 is due **Sunday, January 24, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    total = 0
    for k in range(2, 10, 3):
        total = total + k
    print(k, total)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
