As mentioned, the setup commands are executed at startup (immediately after launching the game, during the splash screen display). As such, they can not be used once the game is started.

List of setup commands:

## Include
Used to include other script files into the game. The script included can contain any combination of setup and game commands - the setup commands are executed immediately after the file is included, while the game commands can be accessed during the game by jumping to the appropriate labels. You can not start the game from an included script - the game always starts from "game.vnets".

**Structure:**

`include <script location>`

**Parameters**

* **script location** - _required_. The relative location of the script file.


## Label
Used to create a label in the script.

**Structure:**

`label <name>`

**Parameters**

* **name** - _required_. The name of the label.


## Character
Used to create a new character or edit the abbreviation of an existing character.

**Structure:**

`character <name> <mood name> <path>` - Create new character.

`character <name> abbreviation <abbreviation>` - Edit the abbreviation of a character.

`character <name> height <heightMultiplier>` - Edit the height of a character. The value is a multiplier; a value of 1 would mean the character is the height of the screen.

`character <name> horizontalOffset <offset>` - Edit the horizontal offset of a character when they are displayed. Value is in pixels.

`character <name> verticalOffset <offset>` - Edit the vertical offset of a character when they are displayed. Value is in pixels.

**Parameters**

* **name** - _required_. The name of the character.
* **mood name** - _optional_. The name of the character mood the following image represents. If left blank, the image will represent the 'default' mood.
* **path** - _optional_. The path to the image of the character in the desired mood. If left blank, no moods/images will be created.
* **abbreviation** - _required_. The abbreviation to add to the character.
* **height** - _required_. The height multiplier of a character. A decimal value larger than 0.
* **offset** - _required_. The offset value in pixels. A whole number, can be negative. Large values can lead to the character being rendered offscreen.

## Color
Used to specify the color of a character. The color is used when the character speaks, for the character's name and/or the border around the character's text. The color is specified in RGB format.

**Structure:**

`color <character name> <R component> <G component> <B component>`

**Parameters**

* **character name** - _required_. The name of the character to be affected.
* **R component** - _required_. The value of the red component of the color (0-255).
* **G component** - _required_. The value of the green component of the color (0-255).
* **B component** - _required_. The value of the blue component of the color (0-255).

## Image
Used to create background images, as well as add additional images to existing characters. The action depends on the format of the command.

**Structure:**

`image <name> <path>`

`image <character name> <mood name> <path>`

**Parameters**

* **name** - _required_. The name of the created background.
* **path** - _required_. The relative path to the image.
* **character name** - _required_. The name of the character the image will be added to.
* **mood name** - _required_. The name of the corresponding mood for the image.

## Sound
Used to create a sound effect.

**Structure:**

`sound <name> <path>`

**Parameters**

* **name** - _required_. The name of the created sound.
* **path** - _required_. The path to the sound file.

## Music
Used to create a background music track.

**Structure:**

`music <name> <path>`

**Parameters**

* **name** - _required_. The name of the created song.
* **path** - _required_. The path to the song file.
## Video
Used to create a playable video.

**Structure:**

`video <name> <path>`

**Parameters**

* **name** - _required_. The name of the created video.
* **path** - _required_. The path to the video file.

## Choice
Used to create and edit choices. The action depends on the command format.

**Structure:**

`choice create <choice name>`

`choice <choice name> set text <choice text>`

`choice <choice name> add <option text> <destination label>`

**Parameters**

* **choice name** - _required_. The name of the choice to be created or edited.
* **choice text** - _required_. The text shown in the text area when the choice is on screen.
* **option text** - _required_. The text shown in the button for a specific option.
* **destination label** - _required_. The script label that the option will lead to if chosen.

## Font
Used to set the font for the game. There are three different places you can set the font for: the user interface (including all the menus and choice buttons), the game text and the character name text.

**Structure:**

`font ui <font name>` - sets the font for the user interface.

`font name <font name>` - sets the font for character names.

`font text <font name>` - sets the font for ingame text.

**Parameters**

* **font name** - _required_. The name of the font family. The engine currently supports only the default windows fonts. If the font name is invalid, the font will remain default.

Next: [Game commands](https://github.com/S11m0niC/VNet/wiki/Game-Commands)