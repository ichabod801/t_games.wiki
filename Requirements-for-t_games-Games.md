Writing a game that works with t_games is one thing. But if you want to write a game that becomes part of the t_games distribution, that game has to meet certain requirements.

## Class Attributes

* If the name of the game is more than six characters long, there must be an aka for that game that is no more than four characters long.
* The game's terminal category must include another game or sub-category.
* A full and clear description of the rules must be provided, including all options and their aliases.
* Credit the game designer if known, or 'Traditional' for games that have been around for a long time. Credit the original programmers of the game if it was originally a computer game.

## Input

* Commands, at least the common ones, should have single character abbreviations.
* Commands from parent classes must be available through handle_cmd or an equivalent.
* It should be as easy as possible to make moves in the game.
* If there is a commonly accepted format for recording moves in the game, it must be usable to enter moves.

## Options

* If the game has options in reality, it must have options in t_games.
* If the game does not have options in reality, it would be nice if it had options in t_games.
* Options should do one thing. If there is a different way to play the game that is commonly used, but requires multiple changes to the game, each individual change should be a different option. Then there should be an option group that ties them all together.
* All bot options count as one option for num_options. Options that only affect the interface should not be counted for num_options.
* All options should have a short abbreviation as an alias. Preferably this would be one character, but two letters are sometimes needed (and reasonable for two word options), and three letters may be acceptable.

## Output

* There should never be double blank lines in the output.
* Blank lines should be used to group output reasonably, as in grouping player turns, grouping logical parts of a player's turn, grouping the results of one action.
* The blank line requirements apply between the game and other parts of the interface as well. Note that the interface and the current games work by putting blank lines before lines of text. If your code does the same, it will be easier to integrate it with the rest of the interface.
* Plurals should be used correctly. Never turn over one cards. Neither shalt thou turn over two card.
* At the end of the game there must be output making it clear how well the player did in the game. At least what rank they finished in.

## Testing

* The basic game should work out of the box. Detailed play testing can be done later.
* Unit test where you can, especially if you have a method that makes calculations.