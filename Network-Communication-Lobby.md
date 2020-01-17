Communication is done with websockets to enable async responses. The connection is closed if the game starts.

## Create a new lobby
Create Lobby Request:

`{"type":"CreateLobby", "playerName":"String"}`

Create Lobby Response: 

`{"type":"CreateLobby", "lobbyName":"String", "playerId":"String"}`

## Join lobby

Join Lobby Request:

`{"type":"JoinLobby", "lobbyName":"String", "playerName":"String"}`

Join Lobby Response:

`{"type":"JoinLobby", "status":Integer, "playerId":"String"}`

status ... 200->success, 404->lobby does not exist

## New player joined lobby
LobbyName not needed as only appropriate clients should get this information.

`{"type":"PlayerJoined", "playerNames":["Name1", "Name2"]}`

## Start first game
Start Game Request:

`{"type":"StartGame", "lobbyName":"String"}`

Start Game Response:

`{"type":"NextGame", "gameEndpoint":"String"}`

### Game Endpoints
1. /game/cocktail-shaker
1. /game/rps
1. /game/clicker
1. /game/bomb
1. /game/tictactoe
1. /game/snake