# Word frequencies

Migrated here after I lost access to my college email upon graduation and could no longer access the original project. The original source is unavailable.

## New Python exercise

Count each word in a sentence, ignoring case. Save the example as `exercise.py` and run `python exercise.py` with Python 3.8 or later.

```python
def frequencies(text):
    counts = {}
    for word in text.lower().split():
        counts[word] = counts.get(word, 0) + 1
    return counts

assert frequencies('') == {}
print(frequencies('Red blue red'))
```

Expected output is `{'red': 2, 'blue': 1}`.
