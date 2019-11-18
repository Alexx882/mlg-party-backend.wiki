Communication is done with websockets to enable async responses. The connection is closed if the game starts.

## Create a new lobby
Create Lobby Request:

`{"type":"CreateLobby"}`

Create Lobby Response: 

`{"type":"CreateLobby", "lobbyName":"String", "playerId":"String"}`

## Join lobby

Join Lobby Request:

`{"type":"JoinLobby", "lobbyName":"String", "playerId":"String"}`

Join Lobby Response:

`{"type":"JoinLobby"}`

## New player joined lobby
LobbyName not needed as only appropriate clients should get this information.

`{"type":"PlayerJoined", "playerName":"String"}`