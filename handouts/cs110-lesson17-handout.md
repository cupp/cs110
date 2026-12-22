# CS 110 Lesson 17 handout: Dictionaries, and default values

Short lectures, alternating with work in pairs, as in Lessons 1 to 16.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson17-dicts.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
votes = ["tea", "coffee", "tea", "water", "tea"]
counts = {}
for v in votes:
    if v in counts:
        counts[v] = counts[v] + 1
    else:
        counts[v] = 1
print(counts, counts["tea"], counts.get("juice", 0), len(counts))
```

______________________________________________

## At a glance

| You write | It does |
|---|---|
| `counts["tea"]` | the value for `"tea"`; a missing key is a `KeyError` |
| `counts.get("tea", 0)` | the value, or 0 if `"tea"` isn't a key |
| `counts[x] = counts.get(x, 0) + 1` | counts `x` |
| `for key, value in counts.items():` | each key with its value |
| `def f(n, unit="step"):` | `unit` is optional; defaults come last |
| `f(5, unit="box")` | a keyword argument names its parameter |
| `stop=None`, then `if stop is None:` | `None` means "not given" |

Never use a list as a default: use `None`, and make the list in the body.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `count_words(text)`. Lowercase, split, count.
2. **Checkpoint 2:** `most_common(counts)`. Keep the best key; ties keep the first.
3. *Stretch A:* `words_with_count(counts, n)`. Sorted.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `count_letters(text, ignore_case=True)`. Letters only.
2. **Checkpoint 4:** `draw_line(grid, y, color, start=0, stop=None)`. Like a `range`.
3. *Stretch B:* `bars(counts, symbol="*", scale=1)`. One line per key.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Spring Break is next week. Work Set 7 is due **Sunday, March 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def price(cost: float, tax: float = 0.1, tip: float = 0.0) -> float:
        return cost + cost * tax + tip

    print(price(10), price(10, 0), price(10, tip=2))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
