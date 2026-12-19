# CS 110 Lesson 5 handout: Strings

Short lectures, alternating with work in pairs, as in Lessons 1 to 4.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson05-strings.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does each `print` show?

```python
bot = "robot"
print(bot[0], bot[4], bot[-1])
print(len(bot))
print(bot[1:3])
```

______________________________________________

## Indexes for "robot"

| Character | `r` | `o` | `b` | `o` | `t` |
|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 |
| Negative index | -5 | -4 | -3 | -2 | -1 |

A slice `word[start:stop]` stops **before** `stop`, like `range`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** initials and a username, from indexes and slices.
2. **Checkpoint 2:** take the date `"2027-01-21"` apart. Number its characters first.
3. *Stretch A:* the middle letter, or two letters, of a word.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

String methods give back a **new** string. Store it: `t = t.lower()`.

1. **Checkpoint 3:** clean up messy text with `strip`, `lower` and `replace`, then use `count` and `find`.
2. **Checkpoint 4:** a word backwards, and spaced out with dashes, using loops over its characters.
3. *Stretch B:* a triangle of ever-longer slices.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 2 is due **Sunday, January 24, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    word = "banana"
    print(word[1:4], word[-2], word.count("an"), word.upper()[0] + word[1:])
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
