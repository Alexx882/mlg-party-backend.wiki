Communication is done with websockets to enable async responses. The connection is closed if the game starts.

## Create a new lobby
Create Lobby Request:
{}

Create Lobby Response: 
{"LobbyName":"String"}

## New player joined lobby
LobbyName not needed as only appropriate clients should get this information.

{"PlayerName":"String"}