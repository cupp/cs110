# CS 110 Lesson 23 handout: Writing a module

Short lectures, alternating with work in pairs, as in Lessons 1 to 22.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson23-modules.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your module's `%%writefile` cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**
- **If Colab restarts**, run the setup cell and your `%%writefile` cells again: Colab forgets files on a restart.

## Warm-up (on your own)

Run the `%%writefile greet.py` cell. Then, without running it, what does this print?

```python
import greet

print(greet.hello("Ada"))
print(greet.__doc__)
```

______________________________________________

## At a glance

| Write | Then |
|---|---|
| `%%writefile name.py` as a cell's **first** line | the cell is saved as `name.py`, not run |
| `import name` | call `name.function(...)` |
| `from name import function` | call `function(...)` directly |
| `importlib.reload(name)` | runs the changed file again (after `import importlib`) |
| `help(name)` | shows the module's docstring and every function's |

A module starts with a docstring and needs its own imports. Python imports a module once per session: after changing the file, run its cell, then reload. `from name import function` copies the function at that moment; after a reload, run the `from` line again, or use `name.function(...)`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `mystats.py`, with `median` (Lesson 19) and `round_half_up` (Lesson 20).
2. **Checkpoint 2:** `typical_score(scores)`, in the notebook, using `mystats`.
3. *Stretch A:* add `spread` to `mystats.py`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `dice.py`, with `roll_dice` (Lesson 20) and `rolls_until_six` (Lesson 21).
2. **Checkpoint 4:** `chance_within(n, trials)`, in the notebook, using `dice`.
3. *Stretch B:* add `self_test` to `dice.py`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 8 is due **Sunday, March 21, 11:59 pm**.

## Exit ticket

Name: ______________________

1. A file `tools.py` holds this:

    ```python
    RATE = 0.5


    def half(x: float) -> float:
        return x * RATE
    ```

    What does this print?

    ```python
    import tools
    from tools import half

    print(tools.half(10), half(4), tools.RATE * 2)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
