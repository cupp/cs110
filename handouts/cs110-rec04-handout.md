# CS 110 Recitation 4 handout: The Game of Life on the Grid

A working session: you and a partner solve one problem in three checkpoints.

## How today works

- **Pairs, one computer.** The driver types; the navigator reads the checkpoint, catches mistakes and suggests the next step. **Swap roles every 10 minutes**, when the instructor calls time.
- **Plan before you code.** Write each function's plan as `#` comments first. The instructor checks your plan before you type code.
- **Use your own copy of the notebook.** Open `cs110-rec04-life.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Re-run after every change**, the function's cell and then its test cell. **Don't edit the setup cell or the test cells.**

## Warm-up (on your own, then with your partner)

What do the two `print` lines show? (`from_strings` turns `"X"` into `True` and anything else into `False`.)

```python
board = [[False, True, False],
         [False, True, False]]
alive = 0
for row in board:
    for cell in row:
        if cell:
            alive = alive + 1
print(alive, board[1][1], len(board), len(board[0]))
print(from_strings(["X.", ".X"]))
```

______________________________________________

## The problem

A board is a table of `True` (alive) and `False` (dead). Every generation, each cell counts its live neighbors among the 8 around it:

| The cell is | Live neighbors | Next generation |
|---|---|---|
| alive | 2 or 3 | stays alive |
| alive | 0, 1, or 4 to 8 | dies |
| dead | exactly 3 | comes alive |
| dead | anything else | stays dead |

**Every cell changes at the same time**: the next board is worked out entirely from the current one.

| You have | It does |
|---|---|
| `from_strings(["..X..", ...])` | a board from strings; `"X"` is alive |
| `to_strings(board)` | the board as strings, easy to read |
| `BLINKER`, `BLOCK`, `GLIDER`, `LONE` | four shapes to try |

## The checkpoints

1. **Checkpoint 1:** `count_neighbors(board, r, c)`. Lesson 31's neighbors, bounds first.
2. **Checkpoint 2 (swap roles):** `next_board(board)`. A **new** board; read only the old one.
3. **Checkpoint 3 (swap roles):** `draw_board(grid, board)`, lime and black, and `run_life(grid, board, generations)`, which returns the last board. Then watch a glider.
4. *Extension:* `count_neighbors_wrap(board, r, c)`. `-1 % 3` is 2.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Choose **Runtime > Restart session and run all**, then **File > Download > Download .ipynb**, and submit the notebook in Canvas, whichever checkpoint you reached.

## Exit question

Names: ______________________ and ______________________

A blinker comes back to where it started every 2 generations, and a block every 1. Why does a block never change? Count one of its cells' live neighbors.

______________________________________________

______________________________________________
