The sixth item in the results for a game is a set of binary flags for things that happened during game play. The flag values are:

* 1: Options were set by the player.
* 2: The debug command was used by the player.
* 4: The game was lost via the quit command.
* 8: The gipf command was used in this game.
* 16: This game was started by the gipf command.
* 32: The xyzzy command was used in this game.
* 64: This game was started by the xyzzy command.
* 128: This game was won using the xyzzy command.
* 256: This game was played as a match.
* 512: This game was played with a cyborg.

Flags above 512 could theoretically be used by individual games to record events in the results. However, those flags might later be required by the t_games system as a whole. Therefore even powers of two (1024, 4096, 16384, and so on) are left open for individual game use, while odd powers of two (2048, 8192, 32768 and so on) are reserved for t_games system use.