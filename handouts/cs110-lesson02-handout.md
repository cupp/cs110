# CS 110 Lesson 2 handout: Numbers and types

Short lectures, alternating with work in pairs, as in Lesson 1.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson02-numbers.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does each line print?

```python
print(10 / 4)
print(10 // 4)
print(10 % 4)
print(type(10 / 5))
```

______________________________________________

## Practice A (after the first lecture)

1. **Checkpoint 1:** minutes to hours (`hours` and `minutes`). Which operator gives the whole hours, and which gives the minutes left over?
2. **Checkpoint 2:** making change. Plan it with a `remaining` variable, and update it after each kind of coin.
3. *Stretch A:* the digits of a three-digit number, and their sum.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** a temperature that arrives as text. Convert it with `float`, and put numbers into the report with `str`.
2. **Checkpoint 4:** a pizza's price per square inch. Use `math.pi`, not 3.14.
3. *Stretch B:* the `(x, y)` of pixel `n` on a grid, using `//` and `%`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 1 is due **Sunday, January 17, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    print(17 // 5, 17 % 5, int(3.9), int("42") + 1)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
