# De Re Publica
A 2D action/strategy game set in ancient Rome during the rule of dictator Cornelius Sulla

You must overthrow this merciless tyrant and return Rome to the republic which it should be!

# Game Design  

## Layout 
There are three levels, each of which is a maze with different Chambers (see chamber docs), which are areas through which the player can navigate using the arrow keys (or WASD). Each level contains different enemies, increasing in difficulty and ability variety by level.

## Combat
Enemy encounters are randomly rolled whenever the player moves. They contain at least 1 enemy. The player chooses between attacking, defending, and using an item from their inventory. The enemies either attack, damaging the player, or use an ability which affects the player's stats. The fights are not purely turn-based. Both the player and the enemies operate on their own timers. You can shorten the duration of your timer by drinking coffee. The Gladiator boss at the end of stage 2 can throw a net over you and slow down your timer. The enemies drop gold, bread, and coffee.

## Boss Fights
In each level, the player must defeat a boss to progress to the next level. These bosses have unique abilities and enhanced stats, as well as flavor text and dialogue fitting their themes.

## NPCs
There are several enemies in the game, each with its own flavor text which is displayed when you fight it. There is also a merchant in each stage which you can buy food and weapons from using the gold you get from enemies (with a new weapon introduced in each stage).

## Items
Items are picked up when the player defeats enemies or buys them from a merchant. They either increase health, or buff speed. There are three weapons the player can get, with one introduced in each stage. A shield to increase defense can be bought in stages 2 and 3. The player's inventory is capped at ten items.

## Minimap
In each level, a map is displayed at the bottom of the screen showing the player's location in the level, the location of the merchant, and the location of the boss.

# Technical design

## Graphics
The GUI that the player interacts with is updated live.

## Save files
The save system uses a custom text serialization format to store data. Each class which can be stored in the save file implements an interface (DS.Storable), which allows the serialization process to be abstracted.

The DS.java file is from an earlier draft of this game with some modifications: https://github.com/tafaulhaber590/deed

If the save data is found to be corrupted, a stack trace will be printed but the program will continue and overwrite the file for save data when you save next.

## Procedural generation
The level maps are generated using the recursive division method, which you can find a description of here: https://en.wikipedia.org/wiki/Maze_generation_algorithm#Recursive_division_method

See README for how to test the generation program.

# Program style

To style the code we used a command line tool called Artistic Style: https://code.tools/man/1/astyle/

We used its option for Stroustrup style because it fits most closely with what we were already doing.
