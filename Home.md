# De Re Publica
A 2D action/strategy game set in ancient Rome during the rule of the dictator Sulla.

You must overthrow this merciless tyrant and return Rome to the republic which it should be!

# Game Design

## Layout 
There are three levels, each of which is a maze with different Chambers(see chamber docs), which are areas through which the player can navigate using the arrow keys (or WASD). Each level contains different enemies, increasing in difficulty and ability variety by level. 

## Combat
Enemy encounters are randomly rolled whenever the player moves. They contain at least 1 enemy. The player chooses between attacking, defending, and using an item from their inventory. The enemies either attack, damaging the player, or use an ability which affects the player's stats.

## Boss Fights
To progress from one level to the next, the player must defeat bosses. These bosses have unique abilities and enhanced stats, as well as flavor text and dialogue fitting their themes. 

## NPCs
The player can find a merchant NPC in each level, with each allowing the player to exchange gold for items, like weapons and food. Technically, the player can ignore NPCs altogether, although this is inadvisable due to the difficulty of completing the game without doing so


## Items
Items are picked up when the player defeats enemies or exchanges gold for them. They either increase health, or buff speed. The player can also buy new weapons from merchants, getting a new one in each level. A shield can also be purchased from the merchants in levels two and three.

# Technical design

## Graphics
The GUI that the player interacts with is updated live, and rendered based on the updated variables. We are using Java's Swing GUI library.

## Controls
The Game class takes a view which the player interacts with as a parameter. Input from the keyboard is processed according to mode. When the player is in a chamber, the arrow keys/WASD control their movement in 4 directions, with diagonal movement achieved by pressing 2 at the same time(ex : northeast = UP + RIGHT). The z key interacts whatever is adjacent to the player.

When in a menu (such as the start or pause menus), up and down control which option is selected, and z selects an option.
Control input is passed through a view, which adjusts the state stored in the instance of the class on which it is based.

## Procedural Generation
The map for each level is procedurally generated on startup. The generation method we are using is the recursive division method, a demonstration of which can be seen here:
https://en.wikipedia.org/wiki/Maze_generation_algorithm#Recursive_division_method

Each chamber is the same apart from the exits which it has, unless it contains a boss or a merchant. Enemy encounters apart from boss fights are randomly rolled. Moving a full square in any direction has a set chance to trigger an enemy encounter, which switches the view from the ChamberView to the BattleView. Inline documentation for these can be found in the code itself.

## Saving
### Overview
The game state at a given point, when the player selects the option to save in the pause menu, is serialized to a file. The precise details of said serialization are too complex and elaborate to precisely detail here, so the following is a summary.

### Nodes
We use objects called Nodes to serialize data from the game. Each type of node is part of a Node class hierarchy. The Root type represents the root of an abstract syntax tree. The file where this is implemented is DS.java, which was carried over from a prior draft of the game found at https://github.com/tafaulhaber590/deed

## Loading
### Overview
Loading works essentially in the reverse of saving, as one would expect. Nodes are constructed from data in the way that they are serialized.
Different objects are loaded from different nodes, so if the constructor for those objects receives a node which is not of the type which it is encoded as, it throws an exception. However, the program does not crash if the save data is found to be corrupt. Instead the data is just overwritten next time the player saves the game.

### Nodes
The save data is loaded from a file and represented as a Root node. See DS.java for precise details and in-line documentation.

## Driver class
The main method is contained in Game.java. It calls the run method of Game.java, which just runs render and update for whatever GameView it is currently displaying. The game class also contains the PlayerState (See PlayerState.java for in-line) because it should not change when views change, but rather should be updated based on action taken and received when such views are displayed.

# Program style

To style the code we used a command line tool called Artistic Style: https://code.tools/man/1/astyle/

We used its option for Stroustrup style because it fits most closely with what we were already doing.