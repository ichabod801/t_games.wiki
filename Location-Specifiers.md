A location specifier allows you to identify cards in a solitaire game no just by rank and suit, but also by where it is in the game. They are done by putting a dash and a letter and/or number after the rank and suit, like as-r3, jc-w, 5s-7. The letters you can use are F (for the free cells), R (for the reserve), T (for the tableau), and W (for the waste). The number indicates which pile within that part of the layout you mean. If only a number is given, it is assumed to be a tableau pile. So as-r3 means the Ace of Spades in the third reserve pile, jc-w means the Jack of Clubs in the waste, and 5s-7 means the Five of Spades in the seventh tableau pile.

## How they work

How they work is rather convoluted, especially in terms of setting the card text so that the program can use the location identifier to make the error messages more clear. Issue #231 has been put in to simplify the code, if I can figure out how.

MultiSolitaire changes the card regular expression to include the location specifier. Note that Solitaire just uses the one from the TrackingCard object. Since it uses findall, it just strips out any location identifiers passed to it. I have thought about switching from findall, so as not to pull cards out of words not intended to be cards. If I do that, I need to take location specifiers into account.

The do_move commands in MultiSolitaire go to TrackingDeck.find. That parses the location identifier, gets the location from the game, and filters the found cards by existence in the location. It also sets the location_text and loc_txt card attributes for all of the found cards. These are used in `TrackingCard.__format__` for full and abbreviated text versions of the card, respectively. After the card is moved, MultiSolitaire.transfer wipes loc_txt and location_text clean.

Location specifiers can also be passed to MultiSolitaire.do_alternate. That method uses MulitSolitaire.find_location to find the locations, and filter the alternate moves by those locations.

Well, that's not as complicated as I thought it was. I guess I don't need to fix it.