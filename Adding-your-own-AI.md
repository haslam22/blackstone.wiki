No longer valid as of 17/11/2018. See [Player](./src/main/java/players/Player.java) for the new interface.


### 1. Create a new Player class
Add a new class which extends [Player](src/main/java/players/Player.java). Look at [RandomPlayer](src/main/java/players/random/RandomPlayer.java) for a simple implementation which only makes a random move on the board:

```
    private Random random;

    /**
     * Create a new player which makes a random move each time.
     * @param info Game information
     */
    public RandomPlayer(GameInfo info) {
        super(info);
        this.random = new Random();
    }

    @Override
    public Move getMove(GameState state) {
        List<Move> moves = state.getAvailableMoves();
        return moves.get(random.nextInt(moves.size()));
    }
```

Each player is instantiated with a GameInfo object telling the player vital game information, e.g. the board size and time limits (per game and per move). Use the constructor to initialize your player and do any initial setup.

When a move is requested, a state object is given to the player containing a few utility functions to determine the current status of the game - moves made, moves available, etc.

### 2. Register your player 

Now register your player name and class in [PlayerRegistry](src/main/java/players/PlayerRegistry.java). PlayerRegistry contains two methods, one for retrieving available players, and one for mapping each player to a class:

```
    public static List<String> getAvailablePlayers() {
        return Arrays.asList(
                "Negamax",
                "Human",
                "Random"
        );
    }

    public static Player getPlayer(GameInfo gameInfo, String playerClassName) {
        switch(playerClassName) {
            case "Negamax":
                return new NegamaxPlayer(gameInfo);
            case "Human":
                return new HumanPlayer(gameInfo);
            case "Random":
                return new RandomPlayer(gameInfo);
            ...
        }
    }
```

Add an entry to `getAvailablePlayers()` and then add another entry to `getPlayer()` mapping the name to the Player class you created.