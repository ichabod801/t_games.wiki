Release v0.50.51a1 broke backward compatibility with cards.py. I know this sort of thing has a bad history in Python for some people, but it seemed necessary to streamline programming games for t_games. Looking back, I could probably make the necessary changes without breaking backward compatibility, but it was a lot of work to make those changes, and it would be a lot of work to redo them. Given that I don't think anyone actually is programming games for t_games besides me, I decided not to put the effort in. However, just in case someone has programmed a card game in t_games, here's how to upgrade it for release v0.50.51a1.

## Cards ##

Cards don't change a lot in terms of backward compatibility, at least if you are using the standard ranks. You can still make a card instance with `Card('A', 'S')`. The main change is that the ranks, suits, rank_names, and suit_names are no longer class attributes of Card. A new FeatureSet class was created, from which sets of ranks and sets of suits are made. Each card now has rank_set and suit_set attributes pointing to all the information they need on names, colors, and values. The feature sets come from the deck which creates the card.

### FeatureSets ###

FeatureSets are objects containing all of the information about a rank or suit. This information is mainly stored in dicts, keyed to the single character abbreviation for the rank or suit. The three dicts are name, color, and value. The names must be defined, colors and values can be left to the default values ('X' for color and 1 for value). The cards module provides STANDARD_RANKS and STANDARD_SUITS (as well as versions for one or two suit decks or decks with wrapping ranks). So `STANDARD_RANKS.names['j'] == 'Jack'`, `STANDARD_SUITS.colors['H'] == 'R'`.

There are also the skip, wrap and an_chars attributes. The skip attribute indicates some ranks are not generally used (like jokers), and they should be skipped over when iterating. The wrap attribute indicates that the ranks wrap from top to bottom (for wrap around straights or building from ace to king in games like Canfield). The an_chars attribute indicates names that should be preceded with an 'an' instead of an 'a'.

Note that in the standard Card class, colors come from suits, and the value of a card is the product of the value of it's suit and the value of it's rank. So in the game of Hearts, all the suits have a value of zero except hearts, which has a value of one. That makes the value of every heart card 1, and the value of every other card 0. Then the Queen of Spades is set to a value of 13 manually. Note that Cards now add by value. So in Hearts you just sum up every card the player has taken in tricks, and that's their score for the hand.

### Creating Cards ###

Card creation is generally left to the Deck class. And you can generally use the fact that cards are equal to their abbreviated string to deal with finding and manipulating cards. That is, `Card('Q', 'S') == 'QS'`, so `Deck.index('QS')` will tell you where in the deck the Queen of Spades is. The same sort of trick works for the 'in' operator and the remove method and so on.

From time to time you need to make an actual card object outside of a Deck object. As stated earlier, if you are using the standard rank and suit sets, you can just use `Card('J', 'D')`, because the default rank and suit set are the standard one. If you are using non-standard rank or suit sets (as in Hearts example above), the easiest way to do it is to use `deck.parse_text()`, where deck is the deck of cards you made for your game. So `deck.parse_text('jd')` will give you a Jack of Diamonds with the same rank and suit sets that the deck is using. Note that the Hand class also has a parse_text method, which uses the rank and suit sets of the Hand's deck attribute.

If you don't have decks or hands in your game, you are going to have to provide the rank and suit sets manually to either the Card class or the card module's parse_text function. Note that you could make a simple wrapper class to do this for you:

```python
class MyCard(Card):

    def __init__(self, rank, suit, down_text = '??'):
        super(Card, self).__init__(rank, suit, down_text, rank_set = MY_RANKS, suit_set = MY_SUITS)
```

## Decks and Hands ##

Decks and Hands can be a bit more of a problem to deal with. Both inherit from the new Pile class, in order to give them the various list methods. This makes things a bit simpler, since anything you would do to Deck.cards or Hand.cards, you can now do directly to the deck or hand instance. However, since Pile inherits from the abstract base class MutableSequence, the signature had to change for both Decks and Hands. Specifically, the first parameter to each class's `__init__` method is now the cards to go into the deck or hand. For Deck this is generally not a big deal, because using unnamed parameters for Deck initialization is not common. Hands, however, are often done with something like `self.trick = Hand(self.deck)`. Before this associated the deck with the hand. Now that puts all of the cards in the deck into the hand, and leaves `self.trick.deck` as None. So you need to change that to `self.trick = Hand(deck = self.deck)`.

For Decks, note that card_class is not a thing any more. Before, a Deck would get the rank and suit information from the card_class attribute. Now it has rank_set and suit_set attributes, and it gets the information from there and passes it down to the Card instances that are part of the deck. It still has the rank and suit attributes, it just pulls those rank_set and suit_set instead of from card_class.

## TrackingCard and TrackingDeck ##

TrackingCard and TrackingDeck still inherit from Card and Deck, respectively. So all of the issues for Cards and Decks mentioned above apply to their tracking versions.