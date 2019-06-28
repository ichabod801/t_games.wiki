The Dollar Game is explained in [this Numberphile video](https://www.youtube.com/watch?v=U33dsEcKgeQ&t=3s). You have a graph of nodes. Each node has an integer value, which may be negative. The goal is to give all the nodes non-negative values (zero or more). The moves are have a node donate (give one dollar to each neighbor) or have a node take (take one dollar from each neighbor).

Note that the total of all node values must be 0 or more or you can't win. If the graph has a total value greater than or equal to the graph's genus (edges_n - vertices_n + 1), it is winnable. So that should be the default, to have it be winnable. But, there are cases where you can win with less money than the genus. So there should be options to mess this up. Maybe allowing you to set the number of vertices, edges, and total value.

So then we have the question of how to display the graph. I was thinking a grid of nodes, with some of them deleted. The nodes would be labelled with letters, so the numbers would be distinct:

```
[A: 2]---[B: 3]
            |  \
            |   \
            |    \
         [C: 1]---[D:-2]---[E: -1]
```

So your moves would be 'donate b' or 'take d'. The question is: how do we allow for a variety of connections, while having a string that clearly displays them? Or do we even worry about graphically displaying them? We could just do a list of nodes, with the connections listed in-line. So the above graph would be:

```
A: 2 (B)
B: 3 (A, C, D)
C: 1 (B, D)
D: -2 (B, C, E)
E: -1 (D)
```

I say start with that, and then if I have time figure out a way to do the graphical display. Note that the list display might be clearer if the neighbors are listed with their values. As in:

```
A: 2 (B: 3)
B: 3 (A: 2, C: 1, D: -2)
C: 1 (B: 3, D: -2)
D: -2 (B: 3, C: 1, E: -1)
E: -1 (D: -2)
```

Then it's at least clear what the results of any move will be. It still would be as easy to see how the moves will affect later moves, but it is easy to implement.

The next question is how do you make a random connected graph? See if someone has solved that problem already. Searching found me this:

> Start at any vertex and do a simple random walk on the graph. Each time a vertex is first encountered, mark the edge from which it was discovered. When all the vertices are discovered, the marked edges form a random spanning tree. This algorithm is easy to code up, has small running time constants, and has a nice proof that it generates trees with the right probabilities.

- David Bruce Wilson

I am assuming that the random walk occurs on a fully connected graph. Once you have the spanning tree, you can added edges at random until you have the number of edges required. However, you could just do it from the grid tree, with diagonal connections. Maybe work that as an option, with the graphical display.