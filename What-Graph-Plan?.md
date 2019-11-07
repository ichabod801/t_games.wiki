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

The Mossbark cycle needs to connect the Battleships/Pig cycle to the Pig/Wumpus cycle, and it needs to include Thoughtful Solitaire (which was not connected when it was released). The plan is Rock-Paper-Scissors -> Slider Puzzle -> Prisoner's Dilemma -> The Dollar Game -> Thoughtful Solitaire -> Chess -> Global Thermonuclear War -> Humarabi. In addition, Slider would gipf to Thoughtful Solitaire (so you didn't have to go through the theoretical games), Canfield would connect to the Prisoner's Dilemma, Blackjack to The Dollar Game, Thoughtful Solitaire to Klondike (duh), and Chess would connect to Mate (duh).

### The Next Direction

I had various ideas about how to move on. We've got the hub and two layers of cycles on top of that. The first thought was to do a third layer, but that seemed like it would decrease connectivity. Starting a second hub seemed to have the same problem by creating a bottle neck. I looked at doing the second layer over again, but reversing the order of the first layer cycles at the end. I wanted to connect merges to forks, thus evening out the nodes. However, a reverse second layer would not have enough connections to make that work. I decided to not worry about layers and cycles, and just worry about filling in where things are lacking connectivity. Connect alleys and merges to alleys and forks, and pull in alleys on the side to flesh them out.

### Flutterleaf

Since we have a ditz game (Snakes and Ladders) I don't want to connect this to the two ditz alleys (Quadrille and Global Thermonuclear War). The other two alleys are in the same cycle, so we don't want to connect them. So let's connect Yukon to Canfield: Yukon -> Slot Machines -> Snakes and Ladders -> Guess a Number -> Canfield. To avoid any new alleys, let's also connect Craps -> Slot Machines, Snakes and Ladders -> Forty Thieves, and Guess a Number -> Ninety-Nine.

### Standingoak

We need to gipf Gin Rummy, Calvin Cards, and Hearts. We want to eliminate the alleys Gargantua, Global Thermonuclear War, and Quadrille. Let's turn those alleys into forks by merging them into the Standingoak games: Quadrille -> Hearts, Gargantua -> Calvin Cards, and Global Thermonuclear War -> Gin Rummy. Then let's do the cycle from a merge to a fork, filling them out. Since these are all card games, let's make the bases non-card games. Valid forks would be Chess, Liar's Dice, Number Guessing, RPS, Slider Puzzle, and Snakes and Ladders. Valid merges would be Backgammon, Hangman, Mate, Prisoner's Dilemma, Slot Machines, The Dollar Game, and Yacht. Let's go with Backgammon -> Hearts -> Calvin Cards -> Gin Rummy -> Liar's Dice. Also, Prisoner's Dilemma should really go to Hangman. Add that in. That makes all of the new game merges. Let's do Calvin Cards -> RPS and Gin Rummy -> Chess, which also fills out two merges.

[[Why Girls in Pillow Fights?]]