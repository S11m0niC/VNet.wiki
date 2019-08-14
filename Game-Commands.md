Game commands are executed during gameplay. They allow you to use the elements you created at startup and actually craft your game.

List of game commands:

## Jump
Used to jump to a label in your scripts. The label can be located in any script and it can be declared before or after the jump command.

**Structure:**

`jump <label name>`

**Parameters**

* **label name** - _required_. The name of the label to jump to.

## Show
Used to show various gameplay elements, depending on the command structure.

**Structure:**

`show <background name> [additional parameters]`

`show <choice name>`

`show <character name> <mood name> <position> [additional parameters]`

**Parameters**

* **background name** - _required_. The name of the background to show.
* **choice name** - _required_. The name of the choice to show.
* **character name** - _required_. The name of the character to show.
* **mood name** - _required_. The name of the mood to show the character in.
* **position** - optional. The onscreen position to show the character in. Can be "left", "center", or "right." If no position is given, the character is shown in center position.

**Additional parameters**

* **pause** - optional_. The game will not execute the next line of script until the player triggers the execution.
* **fade** - _optional_. Specifies the fade-in duration for the background/character. Format: `fade x`, x being the duration in miliseconds. If not specified, the appearance will be instant (no fade-in)

## Clear
Used to clear a character or background from the screen.

**Structure:**

`clear background [additional parameters]` - clears the background.

`clear [additional parameters]` - clears all characters.

`clear <position> [additional parameters]` - clears a specific position.

`clear <character name> [additional parameters]` - clears a specific character.

**Parameters**

* **position** - _required_. The onscreen position of the character to clear. Can be "left", "right" or "center".
* **character name** - _required_. The name of the character to clear. Must correspond with a name of a character currently on screen.

**Additional parameters**

* **pause** - optional_. The game will not execute the next line of script until the player triggers the execution.
* **fade** - _optional_. Specifies the fade-out duration for the background/character. Format: `fade x`, x being the duration in miliseconds. If not specified, the disappearance will be instant (no fade-out)

## Play
Plays a sound effect, song or video.

**Structure:**

`play <sound/song/video name> <volume> [additional parameters]`

**Parameters**

* **sound/song/video name** - _required_. The name of the sound, song or video to be played. If multiple different elements have the same name, the sound effect takes precedence.
* **volume** - _optional_. The volume to play the sound/music/video at. The range is `0.0` to `1.0`. If not specified, the sound/music/video will be played at full volume. This volume is multiplied by the user specified volume in the options.

**Additional parameters**

* **pause** - _optional_. The game will not execute the next line of script until the player triggers the execution.
* **repeat** - _optional_. The game will repeat the sound/music until manually stopped in script. Can not be used on videos.
* **progress** - _optional_. The game will still allow the player to progress through the script by clicking when the video is playing in the background. Only applicable when playing video.
* **hide** - _optional_. The user interface will hide when the video plays, and reappear after the video ends. If you hide the UI manually before or during the video, it will not reappear at the end.

## Stop
Stops a sound effect, background music or both.

**Structure:**

`stop sound [additional parameters]` - Stops the current sound effect.

`stop music [additional parameters]` - Stops the background music.

`stop video [additional parameters]` - Stop the currently playing video.

`stop [additional parameters]` - Stops both the current sound effect and the background music.

**Additional parameters**

* **pause** - _optional_. The game will not execute the next line of script until the player triggers the execution.

## Ui
Hides or shows the game user interface (the character names, lines, borders and buttons). Often used before showing video, as the game does not hide the UI by default. This same effect can be triggered by the player by right clicking on the game window.

**Structure:**

`ui hide [additional parameters]` - Hides the UI.

`ui show [additional parameters]` - Shows the UI.

**Additional parameters**

* **pause** - _optional_. The game will not execute the next line of script until the player triggers the execution.

## Save
Saves the game to the autosave slot.

**Structure:**

`save`

## End
Ends the game and returns the player to the main menu.

**Structure:**

`end`