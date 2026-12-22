# CS 110 Lesson 31 handout: Grids in use

Short lectures, alternating with work in pairs, as in Lessons 1 to 30.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson31-boards.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What do these print? Does any of them cause an error?

```python
mines = [
    ["*", ".", ".", "."],
    [".", ".", "*", "."],
    [".", ".", ".", "*"],
]

print(mines[2][3])
print(mines[-1][0])
print(mines[0][-1])
```

______________________________________________

## At a glance

The neighbors of `(r, c)`:

|  |  |  |
|---|---|---|
| `(r-1, c-1)` | `(r-1, c)` | `(r-1, c+1)` |
| `(r, c-1)` | **`(r, c)`** | `(r, c+1)` |
| `(r+1, c-1)` | `(r+1, c)` | `(r+1, c+1)` |

- **On the board** means `0 <= r < len(board)` and `0 <= c < len(board[0])`. Check it **before** `board[r][c]`: a negative index doesn't crash, it reads the far side of the board.
- Two loops, `for dr in [-1, 0, 1]:` and `for dc in [-1, 0, 1]:`, visit all 9 offsets; skip the cell itself with `if dr != 0 or dc != 0:`.
- A square board's **lines**: each row, each column, and the diagonals `board[i][i]` and `board[i][n - 1 - i]`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `in_bounds(board, r, c)`. One line.
2. **Checkpoint 2:** `count_mines_around(board, r, c)`. Bounds first.
3. *Stretch A:* `hint_numbers(board)`. A new table.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `line_winner(line)`. A line of blanks isn't a win.
2. **Checkpoint 4:** `winner(board)`. Every line, handed to `line_winner`.
3. *Stretch B:* `game_status(board)`. A full board can still have a winner.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Recitation 4, tomorrow, counts neighbors the same way.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    count = 0
    for dr in [-1, 0, 1]:
        for dc in [-1, 0, 1]:
            r = 0 + dr
            c = 2 + dc
            if 0 <= r < 3 and 0 <= c < 4:
                count = count + 1
    print(count)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
