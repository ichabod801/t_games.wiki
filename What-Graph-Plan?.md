First of all, there's the hub: Battleships, Hunt the Wumpus, and Pig. They were the first three games coded, and they can all gipf to each other.

Then there are three cycles from the hub and back to it. The Battleships to Pig cycle (Canfield, Blackjack, Ninety-Nine, Yacht, RPS, and Forty Thieves); the Pig to Hunt the Wumpus cycle (Solitaire Dice, Freecell, Hamurabi, Cribbage, Backgammon, and Connect Four); and the Hunt the Wumpus to Battleships cycle (Hangman, Craps, Crazy Eights, Strategy, Roulette, and Klondike).

With a central hub that's a loop, and three cycles looping from and back to the hub, that makes it a connected graph: you can gipf from any game to any other game. There are also cross links between each pair of cycles that make this easier. That gives rise to the first of three principles for the gipf graph:

1. The graph must be connected.
1. Every node in the graph should have two incoming and two outgoing edges.
1. No node in the graph may have more than three incoming and three outgoing edges.

The second principle will need to be loosely adhered to so that there are node open for new games. Now, you could just link any new node to and from two old nodes, and maintain the first principle. However, I think it would be better to expand on the cycle motif. Note that the third principle means that the nodes in the hub can have no more edges. So new games should come in groups forming a cycle from one current cycle to another current cycle.

### Sparrowleaf

There are five solitaire games in the Sparrowleaf project and two non-solitaire games. The solitaire games are 2-1-2 in the three solitaire sub-categories. If we do the solitaire games within category, Crescent -> Pyramids -> Liar's Dice -> Spider -> Rummy -> Monte Carlo -> Quadrille seems like a good cycle. Having the cycle go from Crazy Eights to Yacht also works well. Rummy to Cribbage and Craps to Monte Carlo should round it out.

#### Update

I didn't have time to do Rummy, Crescent turned out to be a bad idea, Pyramids got replaced with Pyramid, and Bisley took Crescent's place. The solitaire games are now 3-1-1 in the three solitaire sub-categories. So I'm thinking Spider -> Bisley -> Liar's Dice -> Pyramid -> Monte Carlo -> Quadrille. Still Crazy Eights to Yacht. I would like to have a series through the solitaire sub-categories, and Craps -> Monte Carlo still sounds like a good idea. Liar's Dice to Backgammon seems good as well.

It appears we don't have any solitaire to solitaire links. I'm thinking Pyramid -> Spider -> Freecell and Bisley -> Strategy -> Monte Carlo. Actually, reverse the order of those. That would give Freecell three incoming and one outgoing.

### SuperGipf

I should add a game that can gipf to any other game. That way, when people add their own games, and gipf them to a current game, the whole network is still fully connected.

I could also have a game that any game could gipf to (maybe the same one? maybe Gipf?). Since every game couldn't be expected to program a special move for it, it would have to return that it was a random game that the origin game could gipf to. That is, if you do 'gipf gipf' from game A, which can normall gipf to game B or C, gipf would randomly return that it was B or C. This would have to be handled in Game.gipf_check.

[[Why Girls in Pillow Fights?]]