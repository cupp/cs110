# CS 110 Lesson 29 handout: List comprehensions

Short lectures, alternating with work in pairs, as in Lessons 1 to 28.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson29-comprehensions.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What do these print?

```python
print([i * i for i in range(1, 6)])
print([w.upper() for w in ["ox", "yak"]])
print([0 for i in range(3)])
```

______________________________________________

## At a glance

A loop and the same list as a comprehension:

```python
result = []
for x in values:
    result.append(x * 2)

result = [x * 2 for x in values]
```

With a test, to keep only some values:

```python
result = []
for x in values:
    if x > 0:
        result.append(x)

result = [x for x in values if x > 0]
```

Read it as **what** goes in, then **where** the values come from, then **which** ones to keep. A comprehension builds a new list and nothing else: counting, adding up, finding the best and stopping early are still loops.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `fahrenheit(celsius)`. $F = C \times 9 / 5 + 32$.
2. **Checkpoint 2:** `countdown(n)`. Which `range`?
3. *Stretch A:* `bars(values)`. `"#" * 3` is `"###"`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `positives(nums)`. Keep only some.
2. **Checkpoint 4:** `shout_long(words, n)`. Keep some, and change them.
3. *Stretch B:* `get_column(table, c)`. Lesson 28 in one line.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 10 is due **Sunday, April 11, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    words = ["ox", "yak", "emu"]
    print([w[0] for w in words if len(w) == 3],
          len([i for i in range(10, 0, -2)]))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
