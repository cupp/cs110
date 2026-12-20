# CS 110 Lesson 9 handout: Decisions in functions

Short lectures, alternating with work in pairs, as in Lessons 1 to 8.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson09-testing.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what do the three `print` lines show?

```python
def describe(n: int) -> str:
    """Return a few words about n."""
    if n >= 0:
        if n % 2 == 0:
            return "even, not negative"
        return "odd, positive"
    return "negative"


print(describe(7))
print(describe(0))
print(describe(-3))
```

______________________________________________

## Practice A (after the first lecture)

1. **Checkpoint 1:** `shipping(weight, express)`. Two decisions, one after the other.
2. **Checkpoint 2:** `winner(a, b)`. The tie first.
3. *Stretch A:* `triangle_kind(a, b, c)`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Where bugs live

Good test cases cover **every branch**, **every boundary** (the cutoff, and the value just past it), and **the odd cases** (0, the smallest and largest values). A test in the middle of a band can't tell `<` from `<=`.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** the bug hunt. Catch all five wrong versions of `water_state` with `try_water(temp, expected)` lines. Where are the cutoffs?
2. **Checkpoint 4:** `discount_price(total)`. Write your test cases in the plan **before** the code.
3. *Stretch B:* the shipping hunt, with `try_shipping(weight, express, expected)`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 4 is due **Sunday, February 7, 11:59 pm**.

## Exit ticket

Name: ______________________

1. `fare(age)` returns 0 for ages under 5, 2 for ages 5 through 11, and 4 for ages 12 and up. List the fewest ages you'd test to check every boundary, with the answer for each.

    ______________________________________________

2. What was least clear today?

    ______________________________________________
