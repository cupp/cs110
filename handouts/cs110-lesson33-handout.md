# CS 110 Lesson 33 handout: Nested data: a concordance

Short lectures, alternating with work in pairs, as in Lessons 1 to 32.

## How today works

- **Work in pairs on one computer.** The *driver* types; the *navigator* reads the checkpoint aloud, catches mistakes, and suggests the next step. **Swap roles when the second lecture starts.**
- **Use your own copy of the notebook.** Open `cs110-lesson33-concordance.ipynb` from Canvas, choose **File > Save a copy in Drive**, and run the setup cell first.
- **Predict, then run.** Write your prediction before you run any *predict* cell.
- **Re-run after every change.** Run your function's cell again, then its test cell.
- **Don't edit the setup cell or the test cells.**

## Warm-up (on your own)

What do these lines print?

```python
lines = [{"number": 1, "text": "Shall I compare thee to a summer's day?"},
         {"number": 2, "text": "Thou art more lovely and more temperate:"}]

print(len(lines), lines[1]["number"])
print(lines[0]["text"].split()[2])
print(lines[1]["text"][0])
```

______________________________________________

## At a glance

- A **record** is a dictionary with a key for each fact about one thing. Today, one record per line of a poem:

    ```python
    {"number": 7, "text": "And every fair from fair sometime declines,",
     "words": ["and", "every", "fair", "from", "fair", "sometime", "declines"]}
    ```

- Read nested brackets left to right: `records[6]["words"][2]` is the third word of line 7.
- A **concordance** is a dictionary of lists: each word, with the line numbers where it occurs, one per occurrence. In Sonnet 18, `"fair"` is at `[7, 7, 10]`.
- For a new key, make a **new** list: `if word not in index: index[word] = []`, then `index[word].append(...)`.
- Line numbers count from 1, and indexes from 0: line `n` is `records[n - 1]`.
- What counts as "the same word" is a choice: here, case and end punctuation don't matter, but `summer's` and `summer` are different words.

## Practice A (after the first lecture)

1. **Checkpoint 1:** `line_records(lines)`. Numbers from 1, words cleaned.
2. **Checkpoint 2:** `lines_with(records, word)`. Test the words, not the text.
3. *Stretch A:* `longest_line(records)`. The record with the most words.

At the end of Practice A, the solutions go on screen for a minute. If you didn't finish, paste them in.

## Practice B (after the second lecture; swap roles first)

1. **Checkpoint 3:** `build_concordance(records)`. A new list for each new word. Then run the dispersion plot.
2. **Checkpoint 4:** `in_context(records, concordance, word)`. Each line once.
3. *Stretch B:* `hapax_legomena(concordance)`. The words that occur exactly once.

## Before you leave

- Put both partners' names in the notebook's first cell.
- Submit the notebook by the end of the day (**File > Download > Download .ipynb**). You get credit for working the session, not for finishing the stretch problems.
- Lesson 34, tomorrow, is the first review for the final exam.

## Exit ticket

Name: ______________________

1. What does this print?

    ```python
    records = [{"number": 1, "words": ["so", "long"]},
               {"number": 2, "words": ["so", "long", "lives"]}]
    index = {}
    for r in records:
        for w in r["words"]:
            if w not in index:
                index[w] = []
            index[w].append(r["number"])
    print(records[1]["words"][-1], index["long"], len(index))
    ```

    ______________________________________________

2. What was least clear today?

    ______________________________________________
