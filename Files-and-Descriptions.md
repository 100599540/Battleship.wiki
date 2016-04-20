| **File**                | **Location**          | **Descriprions**                      |
| :---------------------: |:----------:           | :-----------------------------------: |
|  Build.sh |/build.sh  | Build the game  |
|  Run.sh | /run.sh |  Run the game |
|  Contributers.txt | /contributer.txt |Show the name of contributors   |
|  Out.txt |/out.txt  |  Show the results after building |
|  Readme.txt | /Readme.txt | Guide to run the program  |
|UtilityFunctions.vb	|src/UtilityFunctions.vb	|Includes a number of utility methods for drawing and interacting with the Mouse|
|Menucontroller.vb	|src/MenuController.vb	|Handles the drawing and user interactions from the menu in the game, including main menu, game menu and setting menu.|
|HighScoreController.vb	|src/HighScoreController.vb|	Controls displaying and collecting high score data|
|GameStates.vb	|src/GameStates.vb	|Present the state of the Battleships game play, control the actions and view displayed to the player|
|GameResource.vb	|src/GameResource.vb	|Controls and uses resources of the game|
|GameLogic.vb	|src/GameLogic.vb	|Open graphics for the game, load resources, start and end the game.|
|GameController.vb	|src/GameController.vb	|Controls the game, managing user input and displaying the current state of the game|
|EndingGameController.vb	|src/EndingGameController.vb	|Managing the interactions at the end of a game|
|DiscoveryController.vb	|src/DiscoveryController.vb	|Handles the battle phases.|
|DeploymentController.vb	|src/DeploymentController.vb	|Controls players actions during the phase|
|AIHardPlayer.vb	|Src/Model/AIHardPlayer.vb	|Controls the AI with difficulty level is hard|
|AIMediumPlayer.vb	|Src/Model AIMediumPlayer.vb	|Controls the AI with Medium difficulty|
|AIOption.vb	|Src/Model/AIOption.vb	|Show the different AI levels|
|AIPlayer.vb	|Src/Model/AIPlayer.vb	|Controls a type of player and generate coordinates and shoot at tiles.|
|AttackResult.vb	|Src/Model/AttackResult.vb	|Give the results of a shot|
|BattleshipsGame.vb	|Src/Model/BattleshipsGame.vb	|Add two players, make sure they are all deployed before starting, allows players to shot and swap turns, checks if players are destroy|
|Direction.vb	|Src/Model/Direction.vb	|Direction the ship can be oriented|
|ISeaGrid.vb	|Src/Model/ISeaGrid.vb	|Defines the read only interface of a Grid, allows each player to see and attack their opponents.|
|Player.vb	|Src/Model/Player.vb	|Checks if all ships are deployed and if all ships are destroyed. A player can also attach.|
|ResultsofAttack.vb	|Src/Model/ResultsofAttack.vb	|Show the results of attacks.|
|SeaGrid.vb	|Src/Model/SeaGrid.vb	|The grid upon which the ships are deployed|
|SeaGridAdapter.vb	|Src/Model/SeaGridAdapter.vb	|Allows for changes in a sea grid view.|
|Ship.vb	|Src/Model/Ship.vb	|Includes the class Ship and all the details of itself|
|ShipName.vb	|Src/Model/ShipName.vb	|The names of all of the ships in the game|
|Tile.vb	|Src/Model/Tile.vb	|Knows location on the grid, if it is a ship and if it has been show before|
|TileView.vb	|Src/Model/TileView.vb	|The values that are viable for a given tile.|
|HighScore.txt	|Resources/HighScore.txt	|Where the high scores are saved|
|Splash.txt	|Resources/animation	|Contains the splash and explosion animation|
|Startup.txt	|Resources/animation	|Contains the SwinGame splash screen|
|FileDialog.txt| Resources/bundles      |List the resouces, including images, texts and sound effects|
|Splash.txt	|Resources/bundles	|Loads all of the resources used by the splash screen|

