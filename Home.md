# De Re Publica
A 2D action/strategy game set in ancient rome during the rule of dictator Sulla

You must overthrow this merciless tyrant and return rome to the republic which it should be!

# Game Design  

## Layout 
There are three levels, each of which is a maze with different Chambers(see chamber docs), which are areas through which the player can navigate using the arrow keys(Or WASD). Each level contains different enemies, increasing in difficulty and ability variety by level. 

## Combat
Enemy encounters are randomly rolled whenever the player moves. They contain at least 1 enemy. The player chooses between attacking, defending, and using an item from their inventory. The enemies either attack, damaging the player , or use an ability which affects the player's stats

## Boss Fights
To progress from one level to the next, the player must defeat bosses. These bosses have unique abilities and enhanced stats, as well as flavor text and dialogue fitting their themes. 

## NPCs
There are various NPCs with whom the player can interact. Some give the player options to exchange gold(ingame currency) Technically, the player can ignore NPCs altogether, although this is inadvisable due to the difficulty of completing the game without doing so


## Items
Items are picked up when the player defeats enemies or exchanges gold for them. They either increase health, or buff speed. 

# Technical design

## Graphics
The GUI that the player interacts with is updated live, and rendered based on the updated variables. We are using java's swing graphics package

## Controls
The Game class takes a view which the player interacts with as a parameter. Input from the keyboard is processed according to mode. When the player is in a chamber, the arrow keys/wasd control their movement in 4 directions, with diagonal movement acheived by pressing 2 at the same time(ex : northeast = UP + RIGHT). The z key interacts whatever is adjacent to the player
When in a menu(such as the start or pause menus) up and down control which option is selected, and z selects an option
Control input is passed through a view, which adjusts the state stored in the instance of the class on which it is based

## Procedural Generation
The map for each level is procedurally generated on startup. The generation method we are using is the recursive maze division method, a demonstration of which can be seen here:
https://en.wikipedia.org/wiki/Maze_generation_algorithm?scrlybrkr=8e2a4bde
Each chamber is the same apart from the exits which it has, unless it contains a boss, merchant, or key. Enemy encounters apart from Boss Fights are randomly rolled; moving in any direction has a set chance to trigger an enemy encounter, which switches the view from the ChamberView to the BattleView. Inline documentation for these can be found in the code itself.

## Saving
### Overview
The game state at a given point, when the player selects the option to save in the pause menu, is serialized to a file. The precise details of said serialization are too complex and elaborate to precisely detail here, so the following is a summary.
### Nodes
We use Objects called Nodes to serialize data from the game
Each of the custom objects in the Game is serialized as a ComplexNode subclass, which contains an ArrayList<Node>. The nodes within this list can themselves be complex or simple; an arbitrary and varying depth is required within a single ComplexNode subclass instance. For example, the serialization of a single Chamber, which contains a sprite : 
The Chamber contains a Square[][](squares being the objects used to represent a single index within a Chamber : see Square.java, Chamber.java)
Each square contains a boolean representing whether it is a wall, and an ArrayList<Sprite>. The ArrayList<Sprite> must be serialized as a complexNode containing several other complexNodes; each sprite itself contains a set of parameters which must be serialized. Therefore, the "Leaves" of the node tree are never at constant depth, necessitating the recursive typing seen here

## Loading
### Overview
Loading works essentially in the reverse of saving, as one would expect. Nodes are constructed from data in the way that they are serialized.
Different objects are loaded from different nodes, so if the constructor for those objects receives a node which is not of the type which it is encoded as, it throws an exception

### Nodes
Nodes are constructed from an output from a file. See DS.java for precise details and in-line documentation

## Driver class
The main method is contained in Game.java. It calls the run method of Game.java, which just runs render and update for whatever GameView it is currently displaying. The game class also contains the PlayerState (See PlayerState.java for in-line) because it should not change when views change, but rather should be updated based on action taken and received when such views are displayed


 






 