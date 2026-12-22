# CS 110 Lesson 19 handout: Lists and functions

Short lectures, alternating with work in pairs, as in Lessons 1 to 18.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson19-aliasing.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
a = [1, 2, 3]
b = a
c = list(a)
b.append(4)
c.append(5)
print(a, b, c, a is b)
```

______________________________________________

## At a glance

| You write | It does |
|---|---|
| `b = a` | a second name for the same list |
| `list(a)`, `a[:]`, `a.copy()` | a new list with the same items |
| `sorted(a)` | a new sorted list; `a` is unchanged |
| `a.sort()` | sorts `a` itself; returns `None` |
| `values[:] = new_list` | replaces every item of the list itself |
| `values = new_list` (in a function) | changes only the local name, not the caller's list |
| `values.remove(x)`, `values.insert(i, x)` | takes out the first `x`; puts `x` at index `i` |

A function gets the caller's list itself. If its docstring doesn't say it changes the list, it mustn't.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `median(nums)`. Leaves `nums` alone.
2. **Checkpoint 2:** `drop_lowest(scores)`. A new list, from a copy.
3. *Stretch A:* `top_n(scores, n)`. `sorted(..., reverse=True)`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `remove_all(values, target)`. Changes the list; no removing inside a `for` loop over it.
2. **Checkpoint 4:** `rotate(values, k)`. Two slices, and `values[:] =`.
3. *Stretch B:* `insert_sorted(values, x)`. Find the place, then `insert`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 7 is due **Sunday, March 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def f(nums: list[int]) -> None:
        nums.append(0)
        nums = [9]
        nums.append(1)

    a = [5]
    f(a)
    b = sorted([3, 1, 2])
    c = [3, 1, 2].sort()
    print(a, b, c)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
