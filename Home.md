On the same repo create a wiki page describing your design and implementation. The wiki page should describe the cloud functions, DB Schema and all the assumptions required to provide authentication. In addition describe any data that is stored on the device or on the server

Welcome to Group 2's Uno Card Game App with Firebase Cloud Functions Wiki!

See the app mockup [here](https://www.google.com). [to-do: change url to mockup url]

Team members: Adrianna McKeown, Kristin Pflug, Vidit Sethi, Kailash Chivhe

## **Firebase Authentication**
User login and registration is handled using Firebase Authentication built-in features. We decided on the email and password authentication method for simplicity.

## **Firebase Firestore** 
Firebase Firestore was used to manage the game data and signaling between the different players [db schema data]

## **Firebase Cloud Functions**
Firebase Cloud Functions were created and used to ensure atomic operations. These Firebase Callable Functions include: 
<dl>
  <dt>createNewGame()</dt>
  <dd>Creates a new game, sets up the game cards and players, & adds the user creating the game as the first player. <br />
      Returns: gameId for the newly created game.</dd>

  <dt>joinGame({gameId: "123XF4848534"})</dt>
  <dd>Enables a user to join the game if the game is still pending the joining of a second player. <br />
      Returns: success or ok if the game is joined, and an exception if the game is not available to be joined by the new player.</dd>

  <dt>drawCard({gameId: "123XF4848534"})</dt>
  <dd>Enables the player to draw a card if it is their turn to play. <br />
      Returns: a card if the player is allowed to draw a card, and an exception if there is an error.</dd>

  <dt>playCard({gameId: "123XF4848534", card:"<Depending on how you encode your card>"}))</dt>
  <dd>Enables the player to play the provided card if it is their turn to play. <br />
      Returns: success or ok if successfully played, and an exception if the card is not allowed, it is not their turn, or if there is any other errors. 
  </dd>

  <dt>leaveGame({gameId: "123XF4848534"})</dt>
  <dd>Enables the player to leave the game, which ends the game, and by makes the other player the winner by default. <br />
      Returns: success or ok if successfully executed, and an exception if the game has already ended, if the player is not part of the game, or if there is any other error.
  </dd>
</dl>



