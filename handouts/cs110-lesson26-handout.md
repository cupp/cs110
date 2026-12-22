# CS 110 Lesson 26 handout: Running time

Short lectures, alternating with work in pairs, as in Lessons 1 to 25.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson26-runtime.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What does this print?

```python
n = 5

full = 0
for i in range(n):
    for j in range(n):
        full = full + 1

triangle = 0
for i in range(n):
    for j in range(i + 1, n):
        triangle = triangle + 1

print("full:", full, " triangle:", triangle)
```

______________________________________________

## At a glance

| Growth | Double n, and the work | Typical code |
|---|---|---|
| logarithmic, about $\log_2 n$ | takes one more step | a loop that halves n; binary search |
| linear, $n$ | doubles | one loop over the items; linear search |
| quadratic, $n^2$ or $n(n-1)/2$ | quadruples | a loop inside a loop over the same items |

**Binary search** works only on a **sorted** list:

```python
low = 0
high = len(nums) - 1
while low <= high:
    mid = (low + high) // 2
    # nums[mid] is the target: return mid
    # nums[mid] is smaller: low = mid + 1
    # nums[mid] is bigger:  high = mid - 1
return -1
```

## Practice A (after the first lecture)

1. **Checkpoint 1:** `count_triangle(n)`. A counter in the triangle loop.
2. **Checkpoint 2:** `count_comparisons(items)`. Count `has_duplicate`'s comparisons; count before the `if`.
3. *Stretch A:* `count_triangle_formula(n)`. No loops; use `//`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `count_halvings(n)`. A counter in a loop that halves.
2. **Checkpoint 4:** `binary_search(nums, target)`. The position, or -1.
3. *Stretch B:* `has_duplicate_sorted(items)`. Sort a copy; compare neighbors.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- **Midterm 2** is **Thursday, April 1**, on Lessons 16 to 26 and Recitation 3, with no notes. Tomorrow's lesson is the review.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    count = 0
    for i in range(8):
        n = 8
        while n > 1:
            n = n // 2
            count = count + 1
    print(count)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
