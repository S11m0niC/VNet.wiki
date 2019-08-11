Choices are the way your player interacts with the game. They are used for selecting what to say, what to do, where to go or any other decision you want the player to make.

They are used in conjunction with labels to guide the progress of the game.

A choice consists of:
* **Name** - The name of the choice, used to edit and display it.
* **Text** - The text describing the choice, displayed in the text area of the user interface.
* **List of options** - A list of options for this choice. Every option corresponds to a button which appears when the choice is displayed.

An option consists of:
* **Text** - The text describing the option. Is written inside the button of the corresponding option.
* **Destination** - The destination label. This is the label the script will jump to if the player selects the option.

The destination label could be just a few lines of dialogue followed by a redirect back to the main story, or changes to certain variables, whole extra scenes, separate branches or even separate endings.

For more information on using choices and branching, refer to the [choice](https://github.com/S11m0niC/VNet/wiki/Setup-Commands#choice) command and [label](https://github.com/S11m0niC/VNet/wiki/Label)/[jump](https://github.com/S11m0niC/VNet/wiki/Game-Commands#jump) pages.