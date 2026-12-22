# CS 110 Lesson 22 handout: Top-down design

Short lectures, alternating with work in pairs, as in Lessons 1 to 21.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson22-design.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what do the two `print` lines show?

```python
def shipping(weight: float) -> float:
    """Return the shipping cost for a parcel (a stub for now)."""
    return 5.0


def order_cost(prices: list[float], weight: float) -> float:
    """Return the total of the prices, plus shipping."""
    return sum(prices) + shipping(weight)


print(order_cost([3.0, 4.5], 12))


def shipping(weight: float) -> float:
    """Return the shipping cost: 2.0, plus 0.5 a kilogram."""
    return 2.0 + 0.5 * weight


print(order_cost([3.0, 4.5], 12))
```

______________________________________________

## At a glance

**Top-down design:**

1. Write the top-level function's plan as if the helpers already work.
2. Give each helper a **stub**: its name, parameters and type hints, and a simple return value.
3. Test the top level.
4. Replace each stub with the real helper, and test the helper on its own.

A function looks up its helpers when it runs, so redefining a helper changes every function that calls it. To test a function alone, replace its helpers with stubs; a stub for a random helper gives one exact answer.

**Before you submit:** delete leftover stubs, then **Runtime > Restart session and run all**.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `best_word(words)`. Calls `word_score`; the stub is enough.
2. **Checkpoint 2:** `word_score(word)`. The real one; calls `letter_value`.
3. *Stretch A:* `can_make(word, tiles)`. Count each letter.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

| Layer | Function |
|---|---|
| top | `series_win_fraction(p, trials)`: Checkpoint 4 |
| middle | `play_series(p, wins_needed=4)`: Checkpoint 3 |
| bottom | `play_game(p)`: given |

1. **Checkpoint 3:** `play_series`. Stop as soon as a side has `wins_needed` wins.
2. **Checkpoint 4:** `series_win_fraction`. Lesson 21's shape. Then run the odds table.
3. *Stretch B:* `series_length(p, wins_needed=4)`. How many games.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 8 is due **Sunday, March 21, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    games = [False, True, True, False, True]
    ours = 0
    theirs = 0
    i = 0
    while ours < 3 and theirs < 3:
        if games[i]:
            ours = ours + 1
        else:
            theirs = theirs + 1
        i = i + 1
    print(ours, theirs, i)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
