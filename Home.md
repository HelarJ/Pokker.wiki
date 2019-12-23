## An implementation of Texas hold'em poker using Python, Pygame and websockets
The project was made for the first semester course "Programmeerimine" in the University of Tartu.

The offline mode (PokkerPygame.py) requires Pygame to run and online mode (PokkerOnline.py) requires Pygame and websockets.
The file pokker.py is a function that takes an input of 5 cards (hand) and then returns the strength of that hand as a string (type) and as a float (exact strength that takes account kickers).

### Features
* 1-23 players
* Dynamic playing field, players cards are put on the table evenly based on how many players there are. 
* Size of the cards and text change as the window size is modified.
* Raising the bet, checking/calling, folding, all-in*
* Input validation - the player cannot make an invalid move
* If a player does not have to or can not make a move, they are skipped (for example if they fold)
* Split pots, there can be multiple winners in every game
* The amount of chips a player has is carried over from game to game (chips are reset every time the program is launched)

\* The game prompts you to go all-in if you don't have enough chips to call a bet, but side pots are not implemented so all-in players are still competing for the main bot, regardless of when the player went all-in. 

### Online mode
Online mode is implemented using a websockets server on another thread.
As the online mode back end is just a modified offline version, it carries over most of the same features.
The front end is a simple webpage made with html and javascript.

Online mode specific features:
* Upon connecting and entering a name, the players can chat with each other using the chatroom. In addition, every move the players make is logged into chat automatically.
* To start a new game, every connected player must click the "ready" button on the web interface
* Every player is sent only the data that they can have so it is not possible to see other players cards
* There is basic input validation on the front end, but everything is double checked on the back end as well
* If a new connection is made during a game, the new player must wait for the round to end in order to join the game, but they can still use the chatroom
* if a connection is dropped during a game that player is automatically folded and the game continues for everyone else

Made by:
[Silver Kolde](https://github.com/SilverKolde) and [Helar Jaadla](https://github.com/HelarJ), 
2019