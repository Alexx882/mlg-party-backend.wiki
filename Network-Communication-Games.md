## Generic Game
Game Result Response:

`{"type":"GameFinished", "winnerId":"String"}`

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

## Quiz
### Server to client
Result of other player
`{"type":"QuizResult", "playerId":"String", "correct":"boolean"}`

### Client to server
Selecting an option
`{"type":"QuizMove", "playerId":"String", "correct":"boolean"}`

## Rock Paper Scissor
### Server to client
Result of other player
`{"type":"RPSResult", "playerId":"String", "option":"enum"}`

### Client to server
Selecting an option
`{"type":"RPSMove", "playerId":"String", "option":"enum"}`