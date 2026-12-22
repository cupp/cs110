# CS 110 Lesson 18 handout: Grouping, sets, and `**kwargs`

Short lectures, alternating with work in pairs, as in Lessons 1 to 17.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson18-groups.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does the `print` line show?

```python
words = ["ant", "bee", "asp", "cat", "bat"]
groups = {}
for w in words:
    first = w[0]
    if first not in groups:
        groups[first] = []
    groups[first].append(w)
print(groups, len(groups["a"]))
```

______________________________________________

## At a glance

| You write | It does |
|---|---|
| `if key not in groups: groups[key] = []` then `groups[key].append(item)` | groups items under their key |
| `set(a_list)` | each value once, no order |
| `a & b`, `a \| b`, `a - b` | in both, in either, only in `a` |
| `sorted(a_set)` | a sorted list |
| `def f(name, **kwargs):` | `kwargs` gathers the keyword arguments into a dictionary |
| `f(**options)` | spreads a dictionary into keyword arguments |

The order in a `def` line: ordinary parameters, then `*args`, then `**kwargs`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `group_by_major(roster)`. A dictionary of lists.
2. **Checkpoint 2:** `compare_rosters(a, b)`. Three sets, three sorted lists.
3. *Stretch A:* `biggest_group(groups)`. The longest list.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `add_counts(counts, **extra)`. Changes the dictionary it's given.
2. **Checkpoint 4:** `label_all(numbers, **options)`. Pass the options on to `label`.
3. *Stretch B:* `with_changes(settings, **changes)`. A changed copy.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 7 is due **Sunday, March 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    a = {1, 2, 3, 4}
    b = {3, 4, 5}

    def count(*args: int, **kwargs: int) -> int:
        return len(args) + len(kwargs)

    print(sorted(a & b), sorted(a - b), count(*b, x=1))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
