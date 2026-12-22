# CS 110 Lesson 32 handout: Pictures as grids

Short lectures, alternating with work in pairs, as in Lessons 1 to 31.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson32-pictures.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What do these lines print?

```python
tiny = [[(255, 0, 0), (255, 255, 255), (0, 0, 255)],
        [(0, 0, 0), (255, 255, 0), (0, 128, 0)]]

print(len(tiny), len(tiny[0]))
print(tiny[1][2])
r, g, b = tiny[0][2]
print(b)
```

______________________________________________

## At a glance

| Color | `(r, g, b)` |
|---|---|
| red | `(255, 0, 0)` |
| yellow (red and green light) | `(255, 255, 0)` |
| black | `(0, 0, 0)` |
| white | `(255, 255, 255)` |
| a gray (equal amounts) | `(128, 128, 128)` |

- A color is an `(r, g, b)` tuple: red, green and blue light, each from 0 to 255.
- A picture is a list of rows. `picture[y][x]` is the color in column `x`, row `y`; `len(picture)` is the height and `len(picture[0])` the width.
- Every color: `[[f(color) for color in row] for row in picture]`.
- **Flip** reverses the order of the rows; **mirror** reverses each row.
- `picture[::-1]` shares its rows with `picture`. A new picture needs new rows: `list(row)` or `row[::-1]`.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `gray(color)`. The average, with `//`.
2. **Checkpoint 2:** `grayscale(picture)`. A new picture.
3. *Stretch A:* `negative(picture)`. `255 - r`, and so on.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `flip(picture)`. Copy each row.
2. **Checkpoint 4:** `mirror(picture)`. Each row reversed.
3. *Stretch B:* `rotate_right(picture)`. A quarter turn clockwise.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 11 is due **Sunday, April 18, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    p = [[1, 2], [3, 4], [5, 6]]
    f = p[::-1]
    m = [row[::-1] for row in p]
    f[0][0] = 0
    print(p[2], m[0])
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
