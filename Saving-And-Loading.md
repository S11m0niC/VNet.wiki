One of the elements of the user interface when in gameplay is the **save button**. It leads to the save game dialog.

The save game dialog prompts the user to save their progress into one of 9 available save slots. If a save already exists in the chosen slot, they will be asked if they want to overwrite that game. Each occupied slot shows a screenshot of the background at the moment of the save, the most recent line of dialogue and the date and time of the save.

***

The main menu contains an option to load a game. This dialog shows the same 9 slots, along with the info for the occupied slots. The player can load a game by clicking on a slot, in which case they are immediately taken to that point in the game.

The game will save the line of script the game was at at the time of the save, along with the entire game environment (background, character images, background music...). Any sound effects and background music will play from the beginning - the position in the track is not saved.

***

The **continue button** is a button which appears in the main menu if there is at least one save game file found. Choosing to continue will load the most recent save. The game checks the 9 manual save slots and the "autosave" slot.

You can trigger an **autosave** in script with the save command. In this case the game will be saved to an additional slot which does not show in the save/load game dialogues. The only way to load these saves is by the "continue" button in the main menu.

The autosave gives you the option to save the game for the player at certain intervals or before major choices.

***

The game also saves the player's preferences from the options menu. These are loaded upon starting the game. They also include the chosen language for the user interface.