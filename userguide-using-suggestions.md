## Using suggestions

If you are stuck on a word, open the word editor (see above) and click **Suggest**.

With **Constrained** checked (the default), results are filtered to words whose letters are compatible with crossing answers and ranked by crossword fitness.. 

![constraints](images/Constraints.png)

If your word list has scores (see [Configuration](Configuration)), each word
also shows its score in green at the right of the row, and the list is sorted
by that score first, with crossing fitness breaking ties. Words with no score
show nothing and are sorted as if they scored 50.

Uncheck **Constrained** to search by pattern alone, ignoring the crossing
letters. Results come back unranked. This is a wider search, not a search of
the whole dictionary: it is still limited to words the length of the slot you
are editing.

### Answers already in the grid are left out

Either way, the list never offers a word you have already used elsewhere in the
puzzle. Plain plurals count as the same word, so with `CAT` filled in somewhere
you will not be offered `CATS`. The rule also covers `-ES`, `-IES` and `-VES`
endings, so `KNIFE` rules out `KNIVES` and `BABY` rules out `BABIES`.

Only *complete* answers elsewhere count, and a word never blocks itself, so
re-suggesting the word you are currently editing still works.

### Scores returned with suggested words

The score is a heuristic, not a probability or percentage.

In this code, each suggested fill is scored by looking at every crossing
word and counting how many dictionary matches would still work if that
suggested letter were placed at the intersection. The candidate’s final
score is the sum of those per-crossing counts, so higher scores mean
“this fill leaves more possible options open for the crossing entries.”
See the `score()` helper inside
[`get_ranked_suggestions()`](https://github.com/philhanna/crossword/blob/main/crossword/use_cases/word_use_cases.py#L224),
which adds up the per-crossing counts, and the
[`letter_freq` buildup](https://github.com/philhanna/crossword/blob/main/crossword/use_cases/word_use_cases.py#L138)
that produces them.

So if a 2-letter suggestion is `ER`, and:
- at position 1 the crossing word could take `E` in 10 matching dictionary words
- at position 2 the crossing word could take `R` in 8 matching dictionary words

then the score is `10 + 8 = 18`. That exact behavior is tested in
[`test_ranks_higher_scoring_candidate_first`](https://github.com/philhanna/crossword/blob/main/crossword/tests/test_word_use_cases.py#L428)
in `test_word_use_cases.py`.

A couple of implications:
- Scores are only meaningful relative to the other suggestions for that same slot.
- They are raw counts, so `18` just means “better supported by current crossers than `3`,” not “18% likely.”
- If all crossers are blank or unconstrained, scores can all be `0`, and the list is still returned.
