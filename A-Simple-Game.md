Let's take a look at a simple game for t_games. For this example we will use the game Pig. There is already a version of Pig in t_games, but we are using a stripped down version of the game here as an example.

```python
"""
piggy_game.py

A game of Pig.

Constants:
CREDITS: The credits for Pig. (str)
RULES: The rules for Pig. (str)

Classes:
Pig: A game of Pig. (game.Game)
PigBot: A simple AI for Pig. (player.Bot)
"""

import random

from .. import dice
from .. import game
from .. import player

CREDITS = """
Game Design: Traditional
Game Programming: Craig "Ichabod" O'Brien
"""

RULES = """
On your turn you can roll the die. If you roll a one, your turn is over and you
score nothing that turn. Otherwise, the roll is added to the turn score. At any
time before you roll a one, you can stop and add the turn score to your score.
The first player to score 100 or more points wins.
"""

class Pig(game.Game):
    """
    A game of Pig (game.Game)

    Methods:
    do_roll: Roll the die. (bool)
    do_stop: Stop rolling and score. (bool)

    Overridden Methods:
    __str__
    game_over
    set_up
    """

    aliases = {'r': 'roll', 's': 'stop'}
    categories = ['Dice Games']
    credits = CREDITS
    move_query = '\nWould you like to roll or stop? '
    name = 'Piggy'
    rules = RULES

    def __str__(self):
        """Human readable text representation. (str)"""
        scores = [(self.scores[player], player) for player in self.players]
        scores.sort(reverse = True)
        lines = ['']
        lines.extend(['{}: {}'.format(player, score) for score, player in scores])
        lines.extend(['', 'Your turn score is {}.'.format(self.turn_score)])
        return '\n'.join(lines)

    def do_roll(self, arguments):
        """
        Roll the die. (r)
        """
        self.die.roll()
        self.current_player.tell('You rolled a {}.'.format(self.die))
        if self.die == 1:
            self.turn_score = 0
            self.current_player.tell('Your turn is over.')
            self.current_player.ask('Press enter to continue: ')
            return False
        else:
            self.turn_score += self.die
            return True

    def do_stop(self, arguments):
        """
        Stop rolling and score the current turn score. (s)
        """
        if self.turn_score:
            self.scores[self.current_player] += self.turn_score
            self.current_player.tell('You scored {} points this turn.'.format(self.turn_score))
            self.turn_score = 0
            return False
        else:
            self.current_player.error('\nYou must roll the die at least once before you can score.')
            return True

    def game_over(self):
        """Check for the end of the game. (bool)"""
        if self.scores[self.current_player] >= 100:
            self.wins_by_score()
            return True

    def set_up(self):
        """Set up the game. (None)"""
        self.players = [self.human, PigBot([self.human])]
        random.shuffle(self.players)
        self.die = dice.Die()
        self.turn_score = 0

class PigBot(player.Bot):
    """
    A bot for a game of Pig. (player.Bot)

    Overridden Methods:
    ask
    """

    def ask(self, prompt):
        """
        Get information from the player. (str)

        Parameters:
        prompt: The question being asked of the player. (str)
        """
        if prompt.startswith('Press enter'):
            return ''
        elif prompt.startswith('\nWould you like'):
            if self.game.scores[self] + self.game.turn_score >= 100:
                return 'stop'
            elif self.game.turn_score < 25:
                return 'roll'
            elif max(self.game.scores.values()) > 75:
                return 'roll'
            else:
                return 'stop'
        else:
            super(PigBot, self).ask(prompt)

    def tell(self, *args, **kwargs):
        """
        Give information to the player. (str)

        Parameters:
        The parameters are the same as those for the print function.
        """
        if args and isinstance(args[0], Pig):
            print('')
        else:
            super(PigBot, self).tell(*args, **kwargs)
```

If you look at the code closely, you may notice that there is not enough code here to run a game. However, a lot of the game play is being taken care of by the t_games objects that are being inherited from. I'm going to step through the code in the order it's processed and explain what's going on.

If the file is named 'piggy_game.py' and stored in a sub-folder of t_games, it will be detected and imported by the t_games interface. (I'm calling it Piggy here to avoid a conflict with the Pig game already in t_games.) The import will load the class definitions. The important part here is the class attributes of the Pig class:

* aliases: The aliases for any commands the game uses. If you want aliases for the game itself, those would go into the aka class attribute as a list of strings.
* categories: This tells the t_games system where to put the game in the game menu.
* credits: A string with the credits for the game.
* move_query: The question asked of the player each turn by the default player_action method.
* name: The name of the game (again, Piggy to not conflict with the game Pig already in t_games)
* rules: A string with the rules of the game.

In addition to credits and rules, you could have an options attribute describing the options for the game. In this trimmed down game we haven't specified any options.

If we select Piggy to play from the t_games interface, it will initialize the game, running a bunch of methods we haven't bothered to over ride. Then the interface will run the play method of the Game instance (which you don't want to over ride). That calls the set_up method. First, set_up sets the players attribute. This is important, it determines the players and the order of play. 

Here we initialize a PigBot. PigBot inherits its initialization from player.Bot, which we don't see here. We pass PigBot a list of the other players in the game. PigBot will choose a random name for itself. The list of the other players allows the PigBot to avoid choosing the same name as another player. In t_games, names are unique identifiers for players, and are used to track scores. So duplicate names will mess everything up.

After shuffling the players list to randomize who goes first, we set up the die used in the game. The Die class allows for customization of the die being rolled, but the default Die is just a standard six-sided die. Finally, set_up initializes the turn_score attribute to 0.

Now Game.play loops through the players list, and runs each of them through the player_action method repeatedly, until player_action returns False. The player_action method is often overridden by games, but for this simple game we can use it's default behavior: print the game instance, and then get a command from the player using the move_query class attribute (see above) as a prompt. If we look at `Pig.__str__`, we see that printing it gives a list of the players and their scores (sorted by score), and the current turn_score.

So now you can enter a command. If you enter the 'roll' command, it will go to the do_roll method; and if you enter the 'stop' command, it will go to the do_stop command. Also remember the aliases class attribute: you can just enter 'r' or 's'. In addition, Pig inherits a bunch of other do_foo methods from game.Game, allowing you to see the rules, do calcuations, or quit the game prematurely.

If you look at the do_roll method, it rolls the die. If the result is one, the player's turn is over, and the turn_score is reset to zero. Otherwise, the roll is added to the current turn_score. Note the return value. If the turn is over, do_roll returns False. This is returned to player_action, which returns it to play. The play method then ends the current player's turn and moves on to the next player. If the return value is True, play continues with the current player, and sends them back to player_action.

You will note that games have a current_player attribute, to tell you who the current player is. In the do_roll method, we use the ask and tell methods of the Player objects. For human players, ask is a wrapper for input, and tell is a wrapper for print. As you will see later, bot players override these methods to determine what their action will be. There is also an error method. For humans, error is just another wrapper for print, but the default behavior for bots is to raise a BotError. There are also other ask methods, like ask_int, ask_card, and ask_int_list, which handle getting valid input of particular types.

If we decide to stop rolling, the do_stop method is similar to do_roll. If we have rolled (turn_score > 0), it adds the turn_score to the player's score. Note that the scores attribute is set up automatically by game.Game, and starts with a zero score for each player. If you haven't rolled, you are given a message that you must roll before you can score. Note that this goes to the previously mentioned error method. For humans it doesn't matter if you use error or tell. However, error raises an exception for bots, which can help pinpoint problems with their AI programming.

Now let's look at what happens when it's the bot's turn. PigBot's ask method knows what the questions it can be asked are. If it rolled a one, it returns an empty string, the bot version of pressing enter. If it is asked to roll or stop, it uses its game attribute to check the state of the game. Each player object has a link back to the game through its game attribute. Theoretically, you could use this to allow your bots to cheat, but we don't do that around here. 

The PigBot strategy is pretty simple. If it has a big enough turn_score to win, it stops. Otherwise it rolls until it gets 25 or more points. However, it keeps going and tries to win if it's opponent is within 25 points of winning.

PigBot's tell method just checks for the game instance, in which case it just prints a blank line. This is pretty common for bots, as the printing the game instance often gives secret information to the player, like their hand of cards. However, if the parameter is a string, it sends it to Bot.tell. Bot.tell looks at the string, and replaces instances of 'you' or 'your' with the bot's name (before printing the string). That way your game output looks like this:

```
Damon: 0
Buckaroo: 0

Your turn score is 6.

Would you like to roll or stop? s
You scored 6 points this turn.

Damon rolled a 4.

Damon rolled a 1.
Damon's turn is over.
```

So you can just use 'you' and 'your' and the output will come out correctly, from the human's perspective.

Finally, there is the game_over method. At the end of each turn (when player_action returns False), Game.play checks the game_over method. If game_over returns True, the game ends. Pig's game_over method checks to see if the current player has won (scored 100 or more). If it has, game_over calls the wins_by_score method. This is a preset method that determines the winner by the highest score, sets the appropriate class attributes based on the various scores, and displays the results to the human. This is enough for a lot of games, but game_over is often overridden. For example, Hearts doesn't use this because the lowest score wins, and Backgammon doesn't use this because the winner depends on where the pieces are.

So that's how to program a basic game that works in the t_games system. For more details on what the base Game class methods are doing, what are important instance attributes, and how to set up options for your game, please see [[Programming Games]]. If you are interested in solitaire games, checkout out [[Programming Solitaire Games]] and [[Rule Checkers]] for details on the Solitaire and MultiSolitare classes.