# CS 110 Lesson 21 handout: Simulation, and testing random code

Short lectures, alternating with work in pairs, as in Lessons 1 to 20.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson21-simulation.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

About what does this print? Will it print the same thing every time?

```python
import random

hits = 0
for i in range(10000):
    if random.random() < 0.3:
        hits = hits + 1
print(hits / 10000)
```

______________________________________________

## At a glance

**A simulation:**

```python
count = 0
for _ in range(trials):
    if <the experiment comes out the way we're asking about>:
        count = count + 1
return count / trials
```

For an average, add up each trial's result instead, then divide by `trials`. "Until something happens" is a `while` loop; count the last try too.

**Testing random code, by properties:**

| Property | Catches |
|---|---|
| every result is in range | `randint(0, 6)`, an off-by-one count |
| every value shows up | a die that can't roll 6 |
| each value about as often as it should (within a tolerance) | a loaded die |

`random.seed(n)` makes the random numbers after it repeat. A property test should pass with any seed.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `fraction_of_sevens(trials)`. Calls `roll_dice(2)`.
2. **Checkpoint 2:** `rolls_until_six()`. A `while` loop; count the 6.
3. *Stretch A:* `average_wait(trials)`. Calls `rolls_until_six()`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `check_range(results, low, high)`. In range, and every value seen.
2. **Checkpoint 4:** `close_to_fair(rolls, sides, tolerance=0.2)`. Each face's count near its share. Then run the four-dice cell.
3. *Stretch B:* `estimate_pi(trials)`. Random points in a square.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 8 is due **Sunday, March 21, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    rolls = [3, 1, 6, 6, 2, 6]
    in_range = min(rolls) >= 1 and max(rolls) <= 6
    print(in_range, len(set(rolls)) == 6, rolls.count(6) / len(rolls))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
