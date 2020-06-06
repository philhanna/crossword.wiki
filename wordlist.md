## WordList

The crossword editor contains a word database,
which is a list of legal crossword words which can be searched
with a simple regular expression to obtain
the sublist of words that match that expression.
For example, for a list of all 4-letter words
that start with "D" and end with "H", the
pattern ```D..H``` will return the list
```
DASH
DISH
DOTH
```
The default list is obtained from 
the Linux ```/usr/share/dict/words``` file,
with

- All words converted to uppercase
- Foreign characters converted to close ASCII equivalents
- Special characters (such as apostrophes) removed
- Word list then re-sorted
- Duplicates removed
