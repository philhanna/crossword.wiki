## Using suggestions

If you are stuck on a word, open the word editor (see above) and click **Suggest**.

With **Constrained** checked (the default), results are filtered to words whose letters are compatible with crossing answers and ranked by crossword fitness.. 

![constraints](images/Constraints.png)

Uncheck **Constrained** to search the full dictionary.

### Scores returned with suggested words

The score is a heuristic, not a probability or percentage.

In this code, each suggested fill is scored by looking at every crossing
word and counting how many dictionary matches would still work if that
suggested letter were placed at the intersection. The candidate’s final
score is the sum of those per-crossing counts, so higher scores mean
“this fill leaves more possible options open for the crossing entries.”
See 
[`word_use_cases.py` line 161](https://github.com/philhanna/crossword/blob/main/crossword/use_cases/word_use_cases.py#L161)
 and the `letter_freq` buildup in line 126
So if a 2-letter suggestion is `ER`, and:
- at position 1 the crossing word could take `E` in 10 matching dictionary words
- at position 2 the crossing word could take `R` in 8 matching dictionary words

then the score is `10 + 8 = 18`. That exact behavior is tested in
`test_word_use_cases.py:416`

A couple of implications:
- Scores are only meaningful relative to the other suggestions for that same slot.
- They are raw counts, so `18` just means “better supported by current crossers than `3`,” not “18% likely.”
- If all crossers are blank or unconstrained, scores can all be `0`, and the list is still returned.
