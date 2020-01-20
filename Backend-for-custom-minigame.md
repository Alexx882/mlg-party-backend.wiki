# Base Classes

## 1. BasicGame

The BasicGame class contains all general information of one game instance.
* **lobbyId** ... the unique identifier of the lobby which is currently playing the game
* **players** ... list of participants
* **playerConnections** ... maps a player instance to its connection. This connection is used to send and receive messages
* **socketHandler** ... handler which is responsible for parsing and processing incoming messages

Methods to implement:
* **_abstract_ startGame()** ... prepares all needed information to start the game. The game instance is also registered at the SocketHandler here.
* **_abstract_ registerResultCallback(Callback<GameFinishedArgs> callback)** ... called when the game is finished and the data about the winner is received.

## 2. GameFactory

This factory class is used to create instances of BasicGame at runtime. It also holds a reference to all subclasses of it and is used by the backend to choose a new game.

Important attributes:
* **_static_ factories** ... holds a reference to every factory available for choosing a random game

## 3. GameWebSocketHandler

Contains general functionality to handle incoming messages and to communicate with the players of a game. 

Important attributes:
* **gameIntances** ... maps the lobbyId to the game instance they are currently playing

Methods to implement:
* **_abstract_ getLogger()** should be retrieved via dependency injection
* **_abstract_ getMessageParser()** should be retrieved via dependency injection

# Example

The running example is the **CocktailShakerGame**. The steps to implement a custom game can be repeated in the same order as described here.

## 1. CocktailShakerGame

```java
public class CocktailShakerGame extends BasicGame<CocktailShakerSocketHandler>
```

The class of the **GameWebSocketHandler** has to be in the BasicGame's generic.

```java
@Override
public void startGame() {
    socketHandler.registerNewGameInstance(this);
}
```

For the CocktailShakerGame, no additional setup is needed, so all the **startGame()** method needs to do is to register the game instance at the SocketHandler.