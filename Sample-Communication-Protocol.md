```
[JUnit GameLeader]: SEND {"playerName":"JUnit GameLeader","type":"CreateLobby"}
[JUnit GameLeader]: RECEIVED {"lobbyName":"9576","playerId":"5","type":"CreateLobby"}
[JUnit Player 1]: SEND {"lobbyName":"9576","playerName":"JUnit Player 1","type":"JoinLobby"}
[JUnit Player 1]: RECEIVED {"status":200,"playerid":"1","type":"JoinLobby"}
[JUnit GameLeader]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1"],"type":"PlayerJoined"}
[JUnit Player 2]: SEND {"lobbyName":"9576","playerName":"JUnit Player 2","type":"JoinLobby"}
[JUnit Player 2]: RECEIVED {"status":200,"playerid":"2","type":"JoinLobby"}
[JUnit GameLeader]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2"],"type":"PlayerJoined"}
[JUnit Player 1]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2"],"type":"PlayerJoined"}
[JUnit Player 3]: SEND {"lobbyName":"9576","playerName":"JUnit Player 3","type":"JoinLobby"}
[JUnit Player 3]: RECEIVED {"status":200,"playerid":"3","type":"JoinLobby"}
[JUnit GameLeader]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3"],"type":"PlayerJoined"}
[JUnit Player 1]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3"],"type":"PlayerJoined"}
[JUnit Player 2]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3"],"type":"PlayerJoined"}
[JUnit Player 4]: SEND {"lobbyName":"9576","playerName":"JUnit Player 4","type":"JoinLobby"}
[mlg.party.lobby.websocket.LobbySocketHandler]: Player(JUnit Player 4) wants to join Lobby(9576)
[JUnit Player 4]: RECEIVED {"status":200,"playerid":"4","type":"JoinLobby"}
[JUnit GameLeader]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3","JUnit Player 4"],"type":"PlayerJoined"}
[JUnit Player 1]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3","JUnit Player 4"],"type":"PlayerJoined"}
[JUnit Player 2]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3","JUnit Player 4"],"type":"PlayerJoined"}
[JUnit Player 3]: RECEIVED {"playerNames":["JUnit GameLeader","JUnit Player 1","JUnit Player 2","JUnit Player 3","JUnit Player 4"],"type":"PlayerJoined"}
[JUnit GameLeader]: SEND {"lobbyName":"9576","type":"StartGame"}
[JUnit Player 2]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit GameLeader]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 1]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 4]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 3]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit GameLeader]: SEND {"playerId":"5","lobbyName":"9576","type":"HelloGame"}
[JUnit GameLeader]: RECEIVED {"status":200,"type":"HelloGame"}
[JUnit Player 1]: SEND {"playerId":"1","lobbyName":"9576","type":"HelloGame"}
[JUnit Player 1]: RECEIVED {"status":200,"type":"HelloGame"}
[JUnit Player 2]: SEND {"playerId":"2","lobbyName":"9576","type":"HelloGame"}
[JUnit Player 2]: RECEIVED {"status":200,"type":"HelloGame"}
[JUnit Player 3]: SEND {"playerId":"3","lobbyName":"9576","type":"HelloGame"}
[JUnit Player 3]: RECEIVED {"status":200,"type":"HelloGame"}
[JUnit Player 4]: SEND {"playerId":"4","lobbyName":"9576","type":"HelloGame"}
[JUnit Player 4]: RECEIVED {"status":200,"type":"HelloGame"}
[JUnit Player 1]: SEND {"lobbyId":"9576","playerId":"1","max":1.9943666,"avg":0.9943666,"type":"CocktailShakerResult"}
[JUnit Player 2]: SEND {"lobbyId":"9576","playerId":"2","max":1.9838358,"avg":0.9838358,"type":"CocktailShakerResult"}
[JUnit Player 3]: SEND {"lobbyId":"9576","playerId":"3","max":1.7363161,"avg":0.7363161,"type":"CocktailShakerResult"}
[JUnit Player 4]: SEND {"lobbyId":"9576","playerId":"4","max":1.397793,"avg":0.397793,"type":"CocktailShakerResult"}
[JUnit GameLeader]: SEND {"lobbyId":"9576","playerId":"4","max":1.397793,"avg":0.397793,"type":"CocktailShakerResult"}
[JUnit Player 1]: RECEIVED {"type":"GameFinished","winnerId":"1"}
[JUnit GameLeader]: RECEIVED {"type":"GameFinished","winnerId":"1"}
[JUnit Player 3]: RECEIVED {"type":"GameFinished","winnerId":"1"}
[JUnit Player 2]: RECEIVED {"type":"GameFinished","winnerId":"1"}
[JUnit Player 4]: RECEIVED {"type":"GameFinished","winnerId":"1"}
[JUnit Player 1]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit GameLeader]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 3]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 4]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
[JUnit Player 2]: RECEIVED {"status":200,"gameEndpoint":"/game/shaker","type":"StartGame"}
```