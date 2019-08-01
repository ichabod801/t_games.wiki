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

Oregon Trail has been added as a super gipf game. It can gipf to any game, and any game can gipf to it. If a game gipfs to it, it gets returned a game that would be a legal gipf, so that every game doesn't have to have a special move for Oregon Trail. This allows games that are added to the system by users to automatically be part of the connected graph.

### Willowbranch

The cycle for the Willowbranch games is short: Solitaire Dice -> Gargantua -> Mate -> Yukon -> Klondike. That connects the That connects the Pig/Wumpus cycle to the Wumpus/Battleships cycle. Note that since Sparrowleaf connects the Wumpus/Battleships cycle to the Battleships/Pig cycle, the next set of games should connect the Battleships/Pig cycle to the Pig/Wumpus cycle. Then we can start connecting the cycles that started with the Sparrowleaf cycle.

### Mossbark

The Mossbark cycle needs to connect the Battleships/Pig cycle to the Pig/Wumpus cycle, and it needs to include Thoughtful Solitaire (which was not connected when it was released). The plan is Rock-Paper-Scissors -> Slider Puzzle -> Prisoner's Dilemma -> The Dollar Game -> Thoughtful Solitaire -> Chess -> Global Thermonuclear War -> Humarabi. In addition, Slider would gipf to Thoughtful Solitaire (so you didn't have to go through the theoretical games), Canfield would connect to the Prisoner's Dilemma, The Dollar Game would connect to Blackjack, Klondike would connect to Thoughtful Solitaire (duh), and Chess would connect to Mate (duh).

[[Why Girls in Pillow Fights?]]