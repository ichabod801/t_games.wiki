Most of the information I have about the design of the whole package is based on the games:

* [[Current Game List]] (do not be fooled, this is not at all current).
* [[Original Game List]] (from a previous version of the package).
* [[108 Games]] (An insanely optimistic goal from some day gone by).

There is also some semi-hidden information about gipfing:

* [[What Graph Plan?]]
* [[Why Girls in Pillow Fights?]]

Note that gipfing is based on the abstract board game Gipf by Kris Burm, and a series of six related game. That's where I got the idea of winning another game allowing you to make a special move in the current game.

This all started a long time ago when I was going to take a three hour ~~tour~~ train ride to my Mom's for Christmas. I was trying to figure out what to do with myself on the train, and I remembered that I was dissatisfied with the statistics that the FreeCell game on my phone was giving. So I figured I would use the train ride to write my own FreeCell game in Python, with the statistics I wanted. By the time I got to my Mom's, I had a working FreeCell game. By the time I got home from Christmas I had programmed a bunch of extra features, including all of the statistics I wanted.

I realized on the trip back that most of the code I had written for FreeCell was applicable to other solitaire games. The same sorts of moves and layouts are common across the genre. So I wrote a SolitaireGames package. That worked with a lot of multiclassing. Each different rule had it's own child class of the main Solitaire class, and you multiclassed together all of the rules you needed for a particular game class.

This led to the idea of a general Game class, to handle some ditzy games I had programmed at work to deal with boredom (namely Pig, Hunt the Wumpus, and Solitaire Dice). This was the beginning of the t_games package. It got rid of the multiclassing, which was too cumbersome. Obviously I still use multiclassing (see player.py), but I much prefer the rules_checkers.py solution to the solitaire issue. 

However, the first attempt failed because I didn't plan out the project appropriately. So I started over again, with lots of detailed planning. The second time failed because I bit of more than I could chew, or at least more than I could chew while working an insane job that literally made me suicidal.

Then I had a bit of luck and managed to retire early. I seriously needed to chill out after that insane job, and I really like to program, so I picked t_games back up again. I didn't really do much planning, because I don't enjoy the planning as much as I enjoy the programming (I believe this is a common problem behind a lot of bad software). However, I had all of the planning from the second attempt in the back of my head, so it all sort of worked out. I hope.