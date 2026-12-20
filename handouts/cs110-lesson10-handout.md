# CS 110 Lesson 10 handout: Lists

Short lectures, alternating with work in pairs, as in Lessons 1 to 9.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson10-lists.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what do the three `print` lines show?

```python
temps = [61, 58, 64, 70]
print(temps[0], temps[-1], temps[1:3], len(temps))
print(64 in temps, 65 in temps)
temps.append(66)
print(temps)
```

______________________________________________

## Lists at a glance

| You write | Gives |
|---|---|
| `values[0]`, `values[-1]`, `values[1:3]` | an item; the last item; a new list |
| `len(values)`, `x in values` | how many items; whether `x` is one of them |
| `for x in values:` | each item in turn |
| `result = []` then `result.append(x)` | a new list, built in a loop |
| `values[i] = new` | changes the list itself (a string can't do this) |

`append` changes the list and returns `None`: write `result.append(x)` on its own line.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `trim(values)`. One slice.
2. **Checkpoint 2:** `evens(values)`. Build a new list.
3. *Stretch A:* `unique(values)`. Use `in`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `replace_all(values, old, new)`. Change the list it's given; return nothing.
2. **Checkpoint 4:** `running_totals(values)`. A new list; two accumulators.
3. *Stretch B:* `reverse_in_place(values)`. Swap from the ends.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 4 is due **Sunday, February 7, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    a = [5, 10, 15, 20]
    a[1] = a[0] + a[-1]
    a.append(len(a))
    print(a[1:3], 15 in a, a)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
