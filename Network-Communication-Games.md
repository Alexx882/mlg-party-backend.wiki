## Generic Game
Game Result Response:

`{"type":"GameFinishedResponse", "winnerId":"String"}`

## Cocktail Shaker
Game Result message to server:

`{"type":"CocktailShakerResult", "playerId":"String", "max":int, "avg":int}`

## TicTacToe
### Server to Client
Invalid Move message:

`{"type":"TicTacToeError","errorMessage":"String"}`

End of Game:

`{"type":"TicTacToeEndGame","endgameScenarioId":int}`

Adding a new move:

`{"type":"TicTacToeMove", "playerId":"String", "x":int, "y":int}`

### Client to Server

Trying to make a new move:

`{"type":"TicTacToeMove", "playerId":"String", "x":int, "y":int}`
