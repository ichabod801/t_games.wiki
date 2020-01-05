This is an outline of the planned changes to the t_games inteface for the Beechgrove project.

A question mark for a bullet indicates a section that still needs consideration. An exclamation point for a bullet indicates an important point. An x for a bullet point is a bullet point that was rejected. The reason for rejection should be in a ! bullet point under the x bullet point.

* board.py (Issue #407)
    * Cell (Issue #408)
        * Give it all the list methods, to match MultiCell, which needs them.
    * Board
        * __getitem__: directly gets cells
        * __setitem__: this could be dangerous, but goes with __getitem__
        * __delitem__: ditto
        * __contains__: cell index on the board
        * consider other dictionary methods as well, all going straight to cells. (Issue #409)
            * maybe board type names, like coordinates and cells for keys and values.
        * It would be nice if Board could handle multiple mappings. (Issue #411)
            * For games like Backgammon, where the coordinates depend on the player.
            x This doesn't really work. 
                * It would either be board[player][location] or board[location][player].
                * No, the first one does work. It sort of screws with the idea of getitem, but it works.
        * A method to validate a piece and position (Issue #410)
            * That is, the postion is on the board and the piece is in that cell.
        * A method to validate a set of locations (Issue #410)
            * For generating wins, like in connect four.
            * Could call it all_in().
        * A method to get all cells with a given piece (find?). (Issue #412)
            * A method/parameter to get all empty cells.
            * A method/parameter to get all non-empty cells.
* cards.py (Issue #413)
    * Card
        * How are cards being used?
            * They are being dealt to various places (piles) in play.
            * They are being dealt to hands.
            * They being moved from place to place (piles and/or hands).
            * They are being sorted in various ways.
            * They are being compared (same suit, same rank, adjacent rank, rank distance, different color)
            * They are being turned up and down.
            * Short and abbreviated names are being looked for just ranks.
                * This argues strongly for a rank object.
        * What underlying data strucutres best support that?
            x I'm thinking numbers, but two dimensional numbers. Coordinates, which I already have in board.
                * Then rank and suit would need to work like numbers.
                    * But that would be a bit odd. J - T = A?
                    * And this would require two classes: one for the range of values, and one for the individual values. Right?
                ! This seems to be adding a lot of stuff that doesn't make sense.
                    * You should only override __add__ if it makes sense to add two of the object.
                    * But making numbers of ranks and suits and coordinates of cards adds every math operation.
                    * Every math operation does not make sense.
            x Paring back from numbers, but sticking with the double class idea.
                * There is probably going to be shared code. The main difference is color in suits.
                    * While I'm not ordering suits yet, this is done in Bridge and other games.
                    * color = None for ranks?
            ! Or I could go ultra simple.  
                * Everything is based on character lists.
                    * The value for sorting/comparisons is the index of the card's character in the character list.
                    * The names are stored in a dictionary, with the characters as the key.
                    * This could all be handled at the deck level, which is where the cards are made.
                        * It would have the character list and name dictionary, calculate and assign all values.
                        ! Or the RankSet and SuitSet classes could have all the information.
                            * Provide them with the chars to the card, and the __init__ does all the calculation.
                            * I think this provides any programming advantages that the double class option has.
                            * The one thing would be changing a card/setting a wild. That could be done with methods.
                                * If the RankSet and SuitSet are stored, it can easily be done, w/ minimal storage.
                            * Issue #327:
                                * self.card_class.rank_names[self.card_class.ranks.index(self.change_rank)] becomes:
                                * self.deck.rank_set.names[self.change_rank] (a 43% reduction in text)
                    * This frontloads all the computation, everything after that is numeric or attribute lookup.
                        * It will increase the memory size of the cards, but that shouldn't be an issue.
                        * I'm tempted to make the strings mutable. A Text object.
                    * Include a value for each rank and suit.
                        * If so, then cards should have __add__ and __sub__
                        * Also, there should be a by_value sort function
                        * Note that values in 99 are not singular, cards can often be used two way.
                    * If I'm avoiding messing with TrackingCard, this can't mess with them either.
        * All of the different ways to refer to a card should be available in the format method.
            * I believe they are.
            * Allow for upper and lower case names.
        * A simple way to get the next card in rank order (or the previous). (issue #415)
            * I could use __add__ and __sub__ but that conflicts with what I want to do with values.
                ! Maybe next and previous method.
                * Or use a value method in a hand that sums by value.
    * Pile (issue #416)
        * Deck and Hand will be doing a lot of the same things with their cards attribute.
        * Have a Pile class that does those things, which Deck and Hand can inherit from.
    * Deck
        * should have all list methods, applying to the cards attribute.
            * sort method
                * by rank then suit.
                * other functions available for by rank, by suit. (issue #348)
            * otherwise they can just feed right into cards.
            * If it has all these, some methods may be a bit redundant.
                * Frex, deck.pick is just random.choice(deck).
                * I should probably leave these in for compatability/sounds right reasons.
        * Deck should have the attributes of it's cards. (Issue #417)
            * It does this to some degree, keep and expand if needed.
        * I have a default score method that I'm not really using.
            * could be used in cribbage, but it would have to take extra parameters.
        * Have a deal_n_each method (issue #343).
            * this would take an integer n and a list players.
            * it would deal n cards to each player in players.
            * have a parameter that sets the first player to get cards.
        * player_hands method: given a list of players, returns the standard dictionary of hands. (issue #418)
            * Should have a parameter for card_class. (Blackjack)
    * Hand
        * Should have all list methods, as per Deck.cards.
        * Hand.find: find cards of specific suits or ranks. (Issue #419)
        * Hand.suits and Hand.ranks: list of available suits or ranks. (Issue #420)
        * Hand.rank_in and Hand.suit_in: contains for ranks or suits. (Issue #421)
        * Have Hand.draw return the drawn card. (Issue #422)
        x Set operations on hands. (too vague)
    * TrackingCard
        * I'm thinking don't mess with this. Solitaire games are working fine.
    * from_text function.
        * Creates a card from a text string, or a hand from a longer text string. (Issue #423)
* dice.py (issue #424)
    * Die
        * All of the number methods, just in case someone needs them. (Issue #425)
        * copy method to make an independent die. (Issue #426)
    * Pool
        * All of the list methods. (Issue #427)
            * Note how the current sort method handles the linking of the dice and values attributes.
        * copy method to make independent dice. (Issue #428)
        * count method giving a list (dictionary?) of counts. (Issue #429)
* game.py (Game) (issue #430)
    * Add a wins_by_score method (issue #329).
        * It would assume multiple players and one winner by score.
            * It would calculate win_loss_draw.
        * Have a parameter for showing the current game state before reporting the win.
        * Have a parameter for doing it silently.
            * Return anything that is calculated but is not an attribute, like human rank and winner.
    * The default method should use a class attribute for the message if it does nothing (issue #325).
    * Make the default player_action more useful (issue #324).
        * You should be able to make a game that relies solely on commands (do_foo), and not have to override this.
    * Add a next_player attribute (issue #345).
        * defaults to None
        * If it is none, the next player is chosen normally.
        * If it is None, the next player is the player given by the attribute.
        * Also get_next method, to get that player without setting them as the current player.
    * Add a skip_player method (issue #346).
        * Skips over one player.
        * Returns the player who was skipped.
        * Note that I sometimes want to use next_player and skip_player.
            * You know who the dealer is, and you want the next player to be the player after the dealer.
            * The programmer shouldn't ahve to do that. Maybe another method to reset the current player.
    * sorted_scores method (issue #431)
        * returns sorted list of player's with their scores, in reverse order.
        x What about a sorted dict, that always iterates based on sorted order by value?
            ! Not worth the bother.
* options.py (no overall issue)
    * Allow for Game Specific option errors (Issue #378).
        * It appears OptionSet.errors is only triggered by errors in standard processing.
            * Confirm this and expand as needed.
* player.py (issue #432)
    * Player
        ? Rethink command handling (Issue #347).
            * See the issue on github for notes on this.
        * have players hash by name. (issue #342).
            * You would also want __eq__ by name, matching with strings.
            * This makes the standard score dictionary and similar dictionaries simpler.
            * It can also be used for taken_names. Pass the players, and check for name in set(players).
                * With __eq__ you wouldn't even need set.
        * consider a Player.ask_card method (issue #349).
            * I would probably also want an ask_card_list method.
            * Note that gin rummy uses set/run abbreviations.
                * Include?
        * Add Player.ask_yes_no (issue #385).
            * This would mean adding a NO attribute to utility.py.
                * It would include the empty string ('') to maintain current functionality.
            * You would have to enter a yes or a no answer.
            * It would return a boolean, so you could just do: if Player.ask_yes_no(query):
* utility.py
    * See if I can think of a way to make the language routines easier to use. (issue #433)
        ? A single parse function, that can do everything based on parameters?
        ? A Text class that overrides __format__.
        ? A class with a format method handling special format types (Grib's idea).
            * I think this is clearer.
            * This doesn't work with f-strings.

```python
class SuitSet(object):

    def __init__(self, chars, names, colors):
        self.chars = chars
        self.names = names
        self.colors = colors

    def __iter__(self):
        return (Suit(char, name, color, self) for char, name in zip(self.chars, self.name, self.colors))

    def __len__(self):
        return len(self.chars)

class Suit(object):

    def __init__(self, char, name, color, suit_set):
        self.char = char
        self.name = name
        self.color = color
        self.suit_set = suit_set
        self.index = self.range.index(self.char)

    def __add__(self, other):
        if isinstance(other, PsuedoNumber) and self.range = other.range:
            return (self.index + other.index) % len(self.range)
        else:
            return NotImplemented
```