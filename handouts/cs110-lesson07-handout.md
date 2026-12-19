# CS 110 Lesson 7 handout: Functions that return values

Short lectures, alternating with work in pairs, as in Lessons 1 to 6.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson07-return.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

Without running it, what does each `print` show?

```python
def double(n: int) -> int:
    """Return twice n."""
    return n * 2


def show_double(n: int) -> None:
    """Print twice n."""
    print(n * 2)


a = double(5)
b = show_double(5)
print(a, b)
print(double(double(3)) + 1)
```

______________________________________________

## return and print

| | `return value` | `print(value)` |
|---|---|---|
| Who gets the value | the code that called the function | a person reading the screen |
| What the call is worth | the value | `None` |
| Does the function keep going? | no: `return` ends it | yes |

A test cell checks what comes back:

```python
check(double, (5,), 10)    # check(function, (arguments,), expected answer)
```

## Practice A (after the first lecture)

1. **Checkpoint 1:** `celsius_to_fahrenheit(c)`. The header is given; return $\frac{9}{5}C + 32$.
2. **Checkpoint 2:** `sum_to(n)`, an accumulator inside a function. Where does `return` go?
3. *Stretch A:* `digit_sum(n)`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

Parameters and variables made inside a function are **local**. A function gets values through its **parameters** and sends one back with **`return`**. It shouldn't read the notebook's variables.

1. **Checkpoint 3:** `hypotenuse(a, b)`, using `math.sqrt`.
2. **Checkpoint 4:** `perimeter(a, b)`, which calls `hypotenuse`. Then write two `check` lines of your own.
3. *Stretch B:* `banner(word, width)`.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 3 is due **Sunday, January 31, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    def f(x: int) -> int:
        """Return twice the sum of x and 3."""
        y = x + 3
        return y * 2
        print("done")


    y = 1
    z = f(y)
    print(y, z)
    print(f(f(0)))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
