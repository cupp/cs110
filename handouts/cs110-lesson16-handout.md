# CS 110 Lesson 16 handout: Tuples and `*args`

Short lectures, alternating with work in pairs, as in Lessons 1 to 15.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson16-tuples.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
point = (3, 7)
x, y = point
x, y = y, x
print(point, x, y, len(point))
```

______________________________________________

## Tuples and `*args` at a glance

| You write | It does |
|---|---|
| `point = (3, 7)` | a tuple: like a list, but it can't change |
| `x, y = point` | unpacks it: matched by position |
| `return low, high` | returns two values as one tuple |
| `for i, item in enumerate(values):` | each index with its item |
| `def f(first, *rest):` | `rest` gathers the extra arguments into a tuple |
| `f(*values)` | spreads a list out into separate arguments |

## Practice A (after the first lecture)

1. **Checkpoint 1:** `min_max(values)`. Two best-so-far variables; return both.
2. **Checkpoint 2:** `first_and_last(values, limit)`. Use `enumerate`.
3. *Stretch A:* `longest_run(values, target)`. Return `(length, start)`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `largest(first, *rest)`. One or more arguments.
2. **Checkpoint 4:** `draw_points(grid, color, *points)`. Each point is `(x, y)`.
3. *Stretch B:* `draw_bars(grid, color, *heights)`. One bar per height.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- No work set is due this week. Work Set 7 is due **Sunday, March 14, 11:59 pm**, after Spring Break.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def ends(word: str) -> tuple[str, str]:
        return word[0], word[-1]

    a, b = ends("tuple")
    print(b, a, ends("hi"))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
