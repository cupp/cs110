# Grid reference (CS 110, `pp1` library)

A grid of colored pixels, like an LED matrix. x is the column (0 at the left) and y is the row (0 at the top). Methods that *act* change the grid;
methods that *answer* give back a value; attributes take no parentheses.

| You write | What it does |
|---------------------------------------------|-------------------------------------------------------|
| `Grid(width, height)` | A new grid, all black; sizes 1 to 64. |
| **Acts** | |
| `grid.set_pixel(x, y, color)` | Color the pixel in column x, row y. |
| `grid.fill(color)` | Color every pixel. |
| `grid.clear()` | Set every pixel back to the background color. |
| **Answers** | |
| `grid.get_pixel(x, y)` | Return the color of the pixel in column x, row y. |
| **Attributes** | |
| `grid.width` | How many columns: x goes from 0 to width&nbsp;-&nbsp;1. |
| `grid.height` | How many rows: y goes from 0 to height&nbsp;-&nbsp;1. |

**Colors.** A name in quotes, such as `'red'`, `'orange'`, `'yellow'`, `'green'`, `'skyblue'`, `'blue'`, `'purple'`, `'white'`, `'gray'`, `'black'`,
or any of the 148 web color names; a code such as `'#ff8800'`;
or an `(r, g, b)` tuple of numbers from 0 to 255. `load_picture(name, width, height)`
gives the picture `'arrow'`, `'mountains'`, `'rainbow'`, `'smiley'` or `'sunset'` as rows of such tuples: `picture[y][x]`.

**Text pictures.** `print(grid)` shows `.` for the background color and otherwise
each color's first letter, capitalized. Here `(0, 0)` is red and `(4, 2)` sky blue:

```
R . . . .
. . . . .
. . . . S
```

**When something goes wrong:**

- Off the grid (here, x = 8 on an 8 x 6 grid): `IndexError: x = 8 is off the grid: x goes from 0 to 7.`
- A misspelled color: `ValueError: 'redd' isn't a color name I know. Did you mean 'red'?`
- Parentheses on an attribute, `grid.width()`: `TypeError: 'int' object is not callable`

**Replay.** When a cell finishes, the picture becomes a replay: step back and
forth through every call your code made, and see which line made it.
