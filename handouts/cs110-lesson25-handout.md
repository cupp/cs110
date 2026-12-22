# CS 110 Lesson 25 handout: Nested loops with lists

Short lectures, alternating with work in pairs, as in Lessons 1 to 24.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson25-pairs.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

How many lines does this print? What are the first and the last?

```python
names = ["Ana", "Ben", "Cy", "Dee"]
for i in range(len(names)):
    for j in range(i + 1, len(names)):
        print(names[i], names[j])
```

______________________________________________

## At a glance

| Inner loop | Pairs you get | How many, for n items |
|---|---|---|
| `for j in range(n):` | every ordered pair, including each position with itself | $n \times n$ |
| `for j in range(i + 1, n):` | each pair of positions once, `i` before `j` | $n(n-1)/2$ |

Loop over **positions**, so two equal items in different places are a pair. A search over pairs can stop at the first match: `return` inside the inner loop leaves both loops; `break` leaves only the inner one. "Not found" goes **after both loops**.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `make_pairs(names)`. A list of tuples.
2. **Checkpoint 2:** `count_pairs_summing_to(nums, target)`. A counter.
3. *Stretch A:* `closest_pair(nums)`. Start from `smallest_gap`.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `has_duplicate(items)`. Two loops; stop at the first match.
2. **Checkpoint 4:** `find_pair(nums, target)`. The first positions `(i, j)`.
3. *Stretch B:* `has_duplicate_fast(items)`. One loop and a set.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Work Set 9 is due **Sunday, March 28, 11:59 pm**.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    nums = [3, 1, 3, 3]
    count = 0
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] == nums[j]:
                count = count + 1
    print(count)
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
