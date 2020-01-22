## Generic Game
Game Result Request:

This has to be added for each game request.

`{"type":CONCRETE_GAME, "lobbyId":"String"}`

Game Result Response:

`{"type":"GameFinished", "winnerId":"String", "ranking":[{"id":"String","name":"String","points":Integer}, ...]}`

## Cocktail Shaker
Game Result message to server:

`{"type":"CocktailShakerResult", "lobbyId":"String", "playerId":"String", "max":int, "avg":int}`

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

### Client to server
Selecting an option
`{"type":"QuizResult", "lobbyId":"String", "playerId":"String", "won":"boolean"}`

## Rock Paper Scissor
### Client to server
Selecting an option
`{"type":"RpsResult", "playerId":"String", "option":"enum"}`

### Server to client
Sending both answers 
`{"type":"RpsReply", "option1":"enum", "option2":"enum"}`