First of all, there's the hub: Battleships, Hunt the Wumpus, and Pig. They were the first three games coded, and they can all gipf to each other.

Then there are three cycles from the hub and back to it. The Battleships to Pig cycle (Canfield, Blackjack, Ninety-Nine, Yacht, RPS, and Forty Thieves); the Pig to Hunt the Wumpus cycle (Solitaire Dice, Freecell, Hamurabi, Cribbage, Backgammon, and Connect Four); and the Hunt the Wumpus to Battleships cycle (Hangman, Craps, Crazy Eights, Strategy, Roulette, and Klondike).

With a central hub that's a loop, and three cycles looping from and back to the hub, that makes it a connected graph: you can gipf from any game to any other game. There are also cross links between each pair of cycles that make this easier. That gives rise to the first of three principles for the gipf graph:

1. The graph must be connected.
1. Every node in the graph should have two incoming and two outgoing edges.
1. No node in the graph may have more than three incoming and three outgoing edges.

The second principle will need to be loosely adhered to so that there are node open for new games. Now, you could just link any new node to and from two old nodes, and maintain the first principle. However, I think it would be better to expand on the cycle motif. Note that the third principle means that the nodes in the hub can have no more edges. So new games should come in groups forming a cycle from one current cycle to another current cycle.