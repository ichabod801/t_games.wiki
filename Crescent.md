This is the layout I came up with for the game of Crescent:

```
                                   ?? ?? ?? ?? ?? ??
                          ?? ?? ?? ?? ?? ??
                  ?? ?? ?? ?? ?? ??
            ?? ?? ?? ?? ?? ??
       ?? ?? ?? ?? ?? ??
   ?? ?? ?? ?? ?? ??
 ?? ?? ?? ?? ?? ??
?? ?? ?? ?? ?? ??                        AC AD AH AS
?? ?? ?? ?? ?? ??                        KC KD KH KS
 ?? ?? ?? ?? ?? ??
   ?? ?? ?? ?? ?? ?? 
       ?? ?? ?? ?? ?? ??
            ?? ?? ?? ?? ?? ??
                  ?? ?? ?? ?? ?? ??
                          ?? ?? ?? ?? ?? ??
                                   ?? ?? ?? ?? ?? ??
```

The indentation is cumulative. Rows 8 and 9 are not indented, rows 7 and 10 are indented 1 space, rows 6 and 11 are indented 1 + 2 = 3 spaces, rows 5 and 12 are indented 1 + 2 + 3 = 6 spaces, and so on until rows 1 and 16 are indented 1 + 2 + ... + 7 = 28 spaces. Rows 8 and 9 also host the foundations, which are right justified with 24 spaces between them and the crescent (initially).

## Rules

This is an analysis of the rules from various sites, as it is not clear to me at all how this game is supposed to be played.

**Conclusion**: Parlett's rules are incomplete and the open/easiness of this game does not follow from other accounts of the game. I could implement an open/easy version of this, but I don't think that is appropriate. I think this game should be scrapped in Sparrowleaf in favor of another. I could just do Black Hole instead, but I'll note that these two games were meant to fill the open/sorters category in the menu. That category seems to be almost entirely Parlett's invention.

### Parlet

* Exposed cards can be sorted
* When you can get no further, bottom card of each pile moves to the top.
   * This can only be done three times.
* You cannot move cards once they are sorted.
  * Foundation to foundation moves are allowed in the "original account."
* "By spreading the [piles] so that all are visible it becomes an open and hence more skillful game.
  * Implies cards should be done, with up as an option.

### Wikipedia

* Tableau is face down.
* Only one card can be moved at a time.
  * Building is up or down by suit.
  * Ranks can wrap (ace on king).
* Foundation to foundation moves are allowed.
* When you can get no further, bottom card of each pile moves to the top.
   * This can only be done three times.

### Solsuite

* Foundation to foundation moves are allowed.
* Only one card can be moved at a time.
  * Building is up or down by suit.
  * Ranks can wrap (ace on king).
* Empty lanes cannot be filled.
* When you can get no further, bottom card of each pile moves to the top.
   * This can only be done three times.

### Onlinesologames (by play)

* Foundation to foundation moves are allowed.
* Only one card can be moved at a time.
  * Building is up or down by suit.
* When you can get no further, bottom card of each pile moves to the top.
   * This can only be done three times.