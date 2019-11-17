Communication is done with websockets to enable async responses. The connection is closed if the game starts.

## Create a new lobby
Create Lobby Request:
`{"type":"createLobby"}`

Create Lobby Response: 
`{"type":"createLobby", "lobbyName":"String"}`

## New player joined lobby
LobbyName not needed as only appropriate clients should get this information.

`{"type":"playerJoined", "playerName":"String"}`