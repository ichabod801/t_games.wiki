Swords would be a hex based combat game, based on Metagaming's Melee.

## The Map

Since the map is hex based, I need a hex board. That is in development at this time. However, how would it be displayed? My first thought was this:

```
         ___     ___
     ___/   \___/   \
    /   \2_5/   \4_6/
    \1_4/   \3_5/   \
    /   \2_4/OR1\4_5/
    \1_3/   \3_4/OR3\
    /   \2_3/   \4_4/
    \1_2/   \3_3/   \
    /HU1\2_2/HU2\4_3/
    \1_1/   \3_2/
```

The numbers at the bottom of the hexes are their coordinates (the idea is that they would remain single digits, using base 36 or 62). The stuff at the top have is the figure in the cell (HU1 = human #1, OR3 = orc #3).

That seemed rather busy, so I though about moving the coordinates to the outer edge, as in most (non-war) game boards:

```
      1  _2_  3  _4_
     ___/   \___/   \
   4/   \___/   \___/6
    \___/   \___/   \
   3/   \___/OR1\___/5
    \___/   \___/OR3\
   2/   \___/   \___/4
    \___/   \___/   \
   1/HU1\___/HU2\___/3
    \___/   \___/2
      1   2   3   4
```

That seemed clearer as to which hexes have pieces. However, since the rows are diagonal, I though cell lookup might be confusing. Note that horizontal rows (with a slight zig-zag) were rejected because they lead to inconsistent offsets. To solve both problems, I came up with a bigger layout:

```
             _____
            /     \    
      _____/       \_____
     /     \       /     \
    /       \__2_4/  OR3  \
    \       /     \       /
     \__1_3/       \__3_4/
     /     \       /     \
    /       \__2_3/  OR1  \
    \       /     \       /
     \__1_2/       \__3_3/
     /     \       /     \
    /  HU1  \__2_2/  HU2  \
    \       /     \       /
     \__1_1/       \__3_2/
```

This shows everything without being too busy, but at the expense of space. You are looking at no more than five or six rows on the screen at a time. You would either need a larger console window, or a fair bit of scrolling.

They all seem to have advantages and disadvantages, so it seemed reasonable to have them be options. However, I am going to put off coding the options and just use the first version for development. I just wanted to archive the possibilities here before moving on.