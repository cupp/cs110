# CS 110 Lesson 20 handout: Libraries and `random`

Short lectures, alternating with work in pairs, as in Lessons 1 to 19.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson20-random.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what do the two `print` lines show?

```python
import math

x = 2.5
print(round(x), math.floor(x), math.ceil(x), round(3.5))
print(int(-2.7), math.floor(-2.7))
```

______________________________________________

## At a glance

| You write | It does |
|---|---|
| `import math`, then `math.floor(x)` | uses a function from a module |
| `round(x)` | nearest whole number; a tie goes to the even neighbor |
| `int(x)` | drops the fraction (toward 0) |
| `math.floor(x)`, `math.ceil(x)` | the next whole number down, up |
| `random.randint(a, b)` | a whole number from `a` to `b`, both ends included |
| `random.choice(items)` | one item, chosen at random |
| `random.shuffle(items)` | shuffles the list itself; returns `None` |

**The naming traps.** A variable named `sum`, `max`, `list` or `len` hides that function. A file named `random.py` hides the module.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `round_half_up(x)`. No `round`.
2. **Checkpoint 2:** `boxes_needed(items, per_box)`. A part-full box counts.
3. *Stretch A:* `round_to(x, step)`. Calls `round_half_up`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `roll_dice(n_dice)`. One roll per die.
2. **Checkpoint 4:** `random_row(grid, y, colors)`. A new color for each pixel.
3. *Stretch B:* `shuffled_copy(items)`. Leaves `items` alone.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 7 is due **Sunday, March 14, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    import math

    x = 3.5
    print(round(x), round(4.5), math.floor(-x), math.ceil(10 / 4), 10 // 4)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
