# CS 110 Lesson 14 handout: Reading a data file

Short lectures, alternating with work in pairs, as in Lessons 1 to 13.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson14-files.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first. It downloads the two data files, `steps.txt` and `weather.csv`; the folder icon at the left of Colab shows them.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.** If Colab restarts, run the setup cell again: it fetches the data files again.

## Warm-up (on your own)

Without running it, what does the `print` line show? The first line of `steps.txt` is `8214`.

```python
with open("steps.txt") as file:
    for line in file:
        print(repr(line), len(line), int(line) + 1)
        break
```

______________________________________________

## Files at a glance

| You write | It does |
|---|---|
| `with open(name) as file:` | opens the file; it closes when the block ends |
| `for line in file:` | each line, as a string ending in `\n` |
| `line.strip()` | removes spaces and `\n` from both ends |
| `int(text)`, `float(text)` | turns text into a number |
| `line.strip().split(",")` | a list of the pieces between the commas, as strings |
| `file.readline()` before the loop | reads (and skips) the header line |

Convert before you compare: as text, `"9" > "10"` is `True`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `read_numbers(filename)`. Strip, skip blank lines, convert.
2. **Checkpoint 2:** `goal_days(filename, goal)`. Call `read_numbers`, then count.
3. *Stretch A:* `longest_streak(filename, goal)`. Lesson 13 on a file.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `warmest_day(filename)`. Skip the header; convert the high.
2. **Checkpoint 4:** `average_range(filename)`. A sum and a count; no days gives `0.0`.
3. *Stretch B:* `warmer_days(filename)`. Remember the day before.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 6 is due **Sunday, February 21, 11:59 pm**. Midterm 1 is **Monday, February 22**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    line = "Thu,52,38\n"
    parts = line.strip().split(",")
    print(len(parts), parts[1] + parts[2], "9" > "10")
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
