The Craps game has a horrible interface, that will be fixed in the next forest release. In addition to problems with the bets, I want to add a layout like on a craps table. This was my first stab at it: 

           +------+
           |{  0 }|
    +---+--+------+--+---+
    | H |( 1)[ 2]( 3)| L |
    | I |[ 4]( 5)[ 6]| O |
    | G |( 7)[ 8]( 9)| W |
    | H |[10][11](12)|   |
    +---+------------+---+
    | E |[13](14)[15]| O |
    | V |(16)[17](18)| D |
    | E |(19)[20](21)| D |
    | N |[22](23)[24]|   |
    +---+------------+---+
    | B |(25)[26](27)| R |
    | L |[28][29](30)| E |
    | C |[34](32)[33]| D |
    | K |(34)[35](36)|   |
    +---+------------+---+
        |{  }{  }{  }|
        +------------+
        |[ F][ S][ T]|
        +------------+

The idea is that the (XX) numbers are red and the [XX] numbers are black. Obviously, the top part would have to switched out for American layouts. I thought only marking the black numbers might be clearer, so I tried this one:

           +------+
           |{  0 }|
    +---+--+------+--+---+
    | H |  1 [ 2]  3 | L |
    | I |[ 4]  5 [ 6]| O |
    | G |  7 [ 8]  9 | W |
    | H |[10][11] 12 |   |
    +---+------------+---+
    | E |[13] 14 [15]| O |
    | V | 16 [17] 18 | D |
    | E | 19 [20] 21 | D |
    | N |[22] 23 [24]|   |
    +---+------------+---+
    | B | 25 [26] 27 | R |
    | L |[28][29] 30 | E |
    | C |[34] 32 [33]| D |
    | K | 34 [35] 36 |   |
    +---+------------+---+
        |{  }{  }{  }|
        +------------+
        |[ F][ S][ T]|
        +------------+

That actually seemed less clear to me. However, I thought some spaces between the numbers might help, so I came up with this:

            +--------+
            | {  0 } |
    +---+---+--------+---+---+
    | H | ( 1) [ 2] ( 3) | L |
    | I | [ 4] ( 5) [ 6] | O |
    | G | ( 7) [ 8] ( 9) | W |
    | H | [10] [11] (12) |   |
    +---+----------------+---+
    | E | [13] (14) [15] | O |
    | V | (16) [17] (18) | D |
    | E | (19) [20] (21) | D |
    | N | [22] (23) [24] |   |
    +---+----------------+---+
    | B | (25) [26] (27) | R |
    | L | [28] [29] (30) | E |
    | C | [34] (32) [33] | D |
    | K | (34) [35] (36) |   |
    +---+----------------+---+
        | {  } {  } {  } |
        +----------------+
        | [ F] [ S] [ T] |
        +----------------+

That I liked, but then I wanted to see what vertical spacing looked like, and came up with this:

            +--------+
            | {  0 } |
    +---+---+--------+---+---+
    |   |                |   |
    | H | ( 1) [ 2] ( 3) | L |
    | I | [ 4] ( 5) [ 6] | O |
    | G | ( 7) [ 8] ( 9) | W |
    | H | [10] [11] (12) |   |
    |   |                |   |
    +---+----------------+---+
    |   |                |   |
    | E | [13] (14) [15] | O |
    | V | (16) [17] (18) | D |
    | E | (19) [20] (21) | D |
    | N | [22] (23) [24] |   |
    |   |                |   |
    +---+----------------+---+
    |   |                |   |
    | B | (25) [26] (27) | R |
    | L | [28] [29] (30) | E |
    | A | [34] (32) [33] | D |
    | C | (34) [35] (36) |   |
    | K |                |   |
    +---+----------------+---+
        | {  } {  } {  } |
        +----------------+
        | [ F] [ S] [ T] |
        +----------------+

That doesn't seem to add anything. It also pushes the diagram to 28 lines as opposed to 22, which seems a bit much for a typical command line window. So, I want to go with the wide format. The idea was to have () represent a chip on the layout. That turned out not to work very well with the vertical words, so I think using an @ there might work. So with bets on multiples of seven, red, high, the first column, and the second dozen, the layout would look like this:

            +--------+
            | {  0 } |
    +---+---+--------+---+---+
    | H | ( 1) [ 2] ( 3) | L |
    | @ | [ 4] ( 5) [ 6] | O |
    | G | (()) [ 8] ( 9) | W |
    | H | [10] [11] (12) |   |
    +---+----------------+---+
    | E | [13] (()) [15] | O |
    | V | (16) [17] (18) | D |
    | E | (19) [20] (()) | D |
    | N | [22] (23) [24] |   |
    +---+----------------+---+
    | B | (25) [26] (27) | R |
    | L | [()] [29] (30) | @ |
    | C | [34] (32) [33] | D |
    | K | (34) [()] (36) |   |
    +---+----------------+---+
        | {()} {  } {  } |
        +----------------+
        | [ F] [()] [ T] |
        +----------------+

I just realized the bets won't work out for all bet types. I could see how to do a row bet, a street bet, and a horizontal pair, but how about a vertical pair or a corner bet? And you would have to use the spaces to show those bets, and it could easily get clogged. I think with different symbols you could do it, but the overlapping of the symbols would be a problem.