DeploymentController.vb – This file is for the start-up phase of the players match where they will position there ships. It allows you to pick which ship you’d like to place, rotate it and pick a location.

DiscoveryController.vb – Is responsible for the players attack phase, it detects where the player clicks on the grid and fires the shot. Processes weather or not it’s a hit or miss and draws the board accordingly followed by text stating the result of the shot.

EndingGameController.vb – After the completion of the game a box is suppose to appear displaying if the player wins or loses and after the play left clicks, presses escape or return they’ll be taken to the high score menu.

GameController.vb - Manages the state of the game such as what screen you’re, creates a new instance of the board/game each time a new game is created, creates the ai based on the difficulty setting, play the animations and sound effects for each hit or miss.

GameLogic.vb – calls loadResources from GameResources.vb , creates the window and plays the background music until the game is closed.

GamesRecourses.vb - Loads in all the resources/assets of the game and stores them in this class.




HighScoreController.vb - Manages everything to do with the high score menu, loads and saves all the scores, compares the scores so that they are sorted in order and displays them all on the screen.

MenuController.vb – Draws all buttons on menu screens and detects when they’re clicked and initiates there respective functions.

UtillityFunctions.vb – Contains all the methods for drawing objects and things within the game such as the ships and the grid. These procedures are called upon when ever a method needs to draw something.

Models
AIPlayer.vb – Is able to randomly generate placement of the AI’s ships and record where it fires and stores that, as to what it does with that information depends on the difficulty of the AI set.
AIOption.vb – Only has the difficulty options and which one is selected.

AIMediumPlayer.vb- Looks for ships when it’s the AI ships and if it has a hit it will fire again on a adjacent tile.

AIHard.vb Looks for ships like the medium ai but also works to determine if its killed the ship or if its facing a different direction.

AttackResult.vb – determines what the result of a fired shot is and returns its value.

Direction.vb – Declares a class that determines a ships orientation	

ISeaGrid.vb – Is the interface for the grid which the game is played on, displaying hit and missed tiles 

SesGrid.vb- Is the interface for the grid in which the game where you deploy your ships for the game

ResultOfAttack- Provides feedback to the player on if they hit or missed a ship with there fire

Ship.vb – an object that is created for each ship containing all of its information such as name, size, hits taken and any other information required about the ship.

ShipName.vb – just a declaration of all the ships names.

TileView.vb – A decleration of different tile states and what the player will see eg sea or hit ship

BattleShipsGame.vb – The overall game manage for the game responsible for creating both players and making sure all ships are deployed before the game starts as well as controlling multiple interactions between the players.

Player.vb – is responsible for everything the player can see and do allows other funtions to initialise and keeps track of the results of the players shots and there score.

Tile.vb – decaration of the object tile which know both its x and y co-ordinate, if its ship or sea and if it’s been hit.

SeaGridAdapter.vb – is responsible for updating the grid each time a changes is made eg a change of ship location or maybe a hit ship.




