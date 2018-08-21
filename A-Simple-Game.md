Let's take a look at a simple t_games game. For this example we will use a number guessing game. 

```python
"""
number_guessing_game.py

A simple game for a tutorial.

Classes:
NumberGuess: A number guessing game. (game.Game)
"""


import random

import t_games.game as game


CREDITS = """
Game Design: Traditional
Game Programming: Craig "Ichabod" O'Brien
"""

RULES = """
You must guess a number between 1 and 100. After each guess, you will be told
if you guessed too high or too low, and given a chance to guess again. If you
can guess the number in less than six turns, you win.
"""


class NumberGuess(game.Game):
	"""
	A number guessing game. (game.Game)

	Overridden Methods:
	game_over
	player_action
	set_up
	"""

	categories = ['Other Games']
	credits = CREDITS
	name = 'Guess a Number'
	rules = RULES

	def game_over(self):
		"""Check to see if the correct guess was made. (bool)"""
		if self.guess == self.number:
			# Set the result and inform the player.
			if self.turns < 6:
				self.win_loss_draw[0] = 1
				self.human.tell('You got it in less than six turns. You win!')
			elif self.turns > 6:
				self.win_loss_draw[1] = 1
				self.human.tell('You got it in more than six turns. That counts as a loss.')
			else:
				self.win_loss_draw[2] = 1
				self.human.tell("You got it in exactly six turns. We'll call it a draw.")
			# Record the score.
			self.scores[self.human.name] = self.turns
			return True

	def player_action(self, player):
		"""
		Get a guess from the player. (bool)

		Parameters:
		player: The current player. (player.Player)
		"""
		guess = player.ask('\nWhat number do you guess? ')
		if guess.isdigit():
			guess = int(guess)
			if 1 <= guess <= 100:
				self.guess = guess
				if self.guess < self.number:
					player.tell('{} is too low.'.format(self.guess))
				elif self.guess > self.number:
					player.tell('{} is too high.'.format(self.guess))
				else:
					player.tell('{} is the correct number!'.format(self.guess))
				return False
			else:
				player.error('Please guess a number from 1 to 100.')
				return True
		else:
			return self.handle_cmd(guess)

	def set_up(self):
		"""Set up the game. (None)"""
		self.number = random.randint(1, 100)
		self.guess = 0
```

Now, it may not seem so simple here. But keep in mind that this game is fully ready to drop into the t_games system. Just put in in the other_games folder and it will appear next time you start the menu, and be available with the play command. While playing the game, you will have access to all of the commands common to games in the system, like quit, rpn, credits, and rules. After you play it, the results for the game will be stored, statistics for the game will be displayed, and you will be asked if you want to play again.

First let's look at the class attributes. The name attribute gives the name of the game as used in the interface. The credits and rule attributes provide the text displayed by the credits and rules commands. Finally, the categories attribute determines where in the interface menu the game will be displayed.

The set_up method will be called first, before game play starts. It picks the number you have to guess, and sets the starting guess to a dummy value.

Once set_up is done, player_action is called repeatedly. It asks the player for a guess. If that guess is a number, it checks if the guess is in a valid range, and if so, whether it is high, low, or correct. If the guess is not a number, it is assumed to be some other command, and that is processed with the inherited handle_cmd method.

One thing to notice is that there is no game loop to repeatedly get guesses from the user. That is handled by Game.play(). Another thing to note is that if an invalid number is entered, the method returns True instead of False. Returning True keeps the game on the same turn. Returning False ends the turn and starts a new one. So this game does not penalize the player for giving an invalid number.

If player_action returns False, game_over is called. The game_over method checks to see if the correct guess is made. It then checks for a win, loss, or draw, informing the user which it is, and recording it in the win_loss_draw attribute. It also sets the scores attribute to record the human's score to the number of turns it took for them to guess the number. Both win_loss_draw and scores are important attributes, as they are part of the results returned by the game.

There you have it, a basic game in the t_games system. How might we make it less basic? One thing we can do is take advantage of a method that the player class has called ask_int:

```python
class NumberGuess2(NumberGuess):
	"""
	A number guessing game. (game.Game)

	Overridden Methods:
	player_action
	"""

	name = 'Guess a Number II'

	def player_action(self, player):
		"""
		Get a guess from the player. (bool)

		Parameters:
		player: The current player. (player.Player)
		"""
		guess = player.ask_int('\nWhat number do you guess? ', low = 1, high = 100)
		if isinstance(guess, int):
			self.guess = guess
			if self.guess < self.number:
				player.tell('{} is too low.'.format(self.guess))
			elif self.guess > self.number:
				player.tell('{} is too high.'.format(self.guess))
			else:
				player.tell('{} is the correct number!'.format(self.guess))
			return False
		else:
			return self.handle_cmd(guess.format(self.guess))
```

The ask_int method is specifically designed for getting integers from the user. Here we specify the high and low parameters to indicate the range of allowed integers. Alternatively, you can provide a valid parameter that is a list or tuple of the allowed values. Here it makes more sense to use low and high. You can also provide a default parameter for when the user just hits enter. The ask_int method will take care of repeatedly asking the user for a number until a valid one is entered.

Now remember, we were treating non-number strings as commands. The ask_int method is aware of this, and if the user's input is not an integer, it is returned by ask_int as a string. So we check to see if the returned guess is an integer. If it is, we know it's in the valid range, and we just check for low, high, or correct. If guess is not an integer, we try to process it as a command.

Since we're putting all this effort into catching a processing commands, why don't we make some?

```python
class NumberGuess3(NumberGuess):
	"""
	A number guessing game. (game.Game)

	Overridden Methods:
	player_action
	"""

	aliases = {'m': 'minus', 'p': 'plus'}
	name = 'Guess a Number III'

	def check_guess(self):
		"""Check if a guess is low, high, or correct. (None)"""
		if self.guess < self.number:
			self.human.tell('{} is too low.'.format(self.guess))
		elif self.guess > self.number:
			self.human.tell('{} is too high.'.format(self.guess))
		else:
			self.human.tell('{} is the correct number!'.format(self.guess))

	def do_minus(self, argument):
		"""
		Subtract the argument from the guess, and guess the result. (m)
		"""
		if argument.isdigit() and self.guess - int(argument) >= 0:
			self.guess -= int(argument)
			self.check_guess()
			return False
		else:
			self.human.error('Invalid argument to minus: {!r}.'.format(argument))
			return True

	def do_plus(self, argument):
		"""
		Add the argument to the guess, and guess the result. (p)
		"""
		if argument.isdigit() and self.guess + int(argument) <= 100:
			self.guess += int(argument)
			self.check_guess()
			return False
		else:
			self.human.error('Invalid argument to plus: {!r}.'.format(argument))
			return True

	def player_action(self, player):
		"""
		Get a guess from the player. (bool)

		Parameters:
		player: The current player. (player.Player)
		"""
		guess = player.ask_int('\nWhat number do you guess? ', low = 1, high = 100)
		if isinstance(guess, int):
			self.guess = guess
			self.check_guess()
			return False
		else:
			return self.handle_cmd(guess.format(self.guess))
```

The first thing to note is the aliases class attribute. This allows us to assign 'shortcuts' for the commands we create. In this case, we can use 'm' for the 'minus' command and 'p' for the 'plus' command. We have also refactored the check_guess method out of the player_action method. This makes it available to our minus and plus commands, which give new ways to guess another number. 

Using do_something as a method name makes 'something' a command in t_games. You may remember this from the cmd module. So the new do_minus and do_plus methods make minus and plus commands in the game. They allow you to make relative adjustments to your previous guess, and guess the adjusted number. Note how if you enter a valid number as the argument to the command, the methods return False, otherwise they return True. This values is then returned by handle_cmd, and then returned by player_action, thus keeping the same methodology of not penalizing the player for an invalid guess. Also note that the docstrings for do_plus and do_minus don't use the same format as the other methods I've written. The docstrings are the help text for the commands, so you can type 'help plus' and get the explanation given in the docstring.

Those are the basics of programming a game for the t_games system. Hopefully that's enough for you to get started with. If it's not, check out the [[Programming Games]] page, which has more detail on what is going on under the hood, or [[Programming Solitaire Games]] and [[Rule Checkers]] for details on games based on the Solitaire and MultiSolitaire classes. Or check out the Game class itself and the games that have already been programmed as sub-classes of it.