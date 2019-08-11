Text commands are in reality just variations of a single command. If you do not begin a script line with a keyword, the game will interpret it as a text line.

There are several options for displaying text:

## Protagonist thoughts
For the thoughts of the player character, meaning text which is not spoken out loud. If the player character's name has been set, it will be displayed above the text. Quote marks will not be displayed around the text.

**Structure:**

`<protagonist name> <"text"> thought`

**Parameters:**
* **protagonist name** - _required_. The name of the protagonist. Can be replaced with "PC", for short or for unnamed protagonists.
* **text** - _required_. The text that will appear in the text area.

## Protagonist speech
For the speech of the player character. If the player character's name has been set, it will be displayed above the text.

**Structure:**

`<protagonist name> <"text">`

**Parameters:**
* **protagonist name** - _required_. The name of the protagonist. Can be replaced with "PC", for short or for unnamed protagonists.
* **text** - _required_. The text that will appear in the text area.

## Unknown character speech
For the speech of unknown characters. (Characters not created in the engine). Their names will not be colored. If a name is not provided (empty quotes), this is structurally identical to protagonist speech.

**Structure:**

`<"name"> <"text">`

**Parameters:**
* **name** - _required_. The name of the character. The quotes are mandatory, they can be left empty for unnamed characters.
* **text** - _required_. The text that will appear in the text area.


## Known character speech
For the speech of known characters. Their name will be colored.

**Structure:**

`<character name> <"text">`

`<character abbreviation> <"text">`

**Parameters:**
* **character name** - _required_. The name of the character. Must correspond with an existing character. The name will be colored to the character's color.
* **character abbreviation** - _required_. Can be used instead of the character name.
* **text** - _required_. The text that will appear in the text area.