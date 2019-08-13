Igralni ukazi se izvedejo med igro. Omogočajo prikaz in uporabo elementov, ustvarjenih v nastavitvenih ukazih.

Seznam igralnih ukazov:

## Jump
Za skok na določeno oznako. Oznaka se lahko nahaja v poljubni skripti in na poljubnem mestu, pred ali za ukazom skoka.

**Struktura:**

`jump <ime oznake>`

**Parametri**

* **ime oznake** - _obvezno_. Ime oznake, na katero želite skočiti.

## Show
Za prikaz raznih elementov igre - odvisno od strukture ukaza.

**Struktura:**

`show <ime ozadja> [dodatni parametri]`

`show <ime izbire>`

`show <ime lika> <ime razpoloženja> <položaj> [dodatni parametri]`

**Parametri**

* **ime ozadja** - _obvezno_. Ime ozadja za prikaz.
* **ime izbire** - _obvezno_. Ime izbire za prikaz.
* **ime lika** - _obvezno_. Ime lika za prikaz.
* **ime razpoloženja** - _obvezno_. Ime razpoloženja lika.
* **položaj** - _neobvezno_. Pozicija, na kateri naj se lik prikaže. Lik se lahko nahaja "left" (leva stran zaslona), "center" (sredina zaslona) ali "right" (desna stran zaslona). Če pozicija ni podana, se bo lik nahajal na sredini.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.
* **fade** - _neobvezno_. Določi trajanje "fade in" animacije za ozadje/lik. Format: `fade x`, x je trajanje v milisekundah. Če ni podano, se bo ozadje/lik pojavilo v trenutku brez animacije.

## Clear
Za brisanje ozadja/lika z zaslona.

**Struktura:**

`clear background [additional parameters]` - odstrani ozadje.

`clear [additional parameters]` - odstrani vse like.

`clear <position> [additional parameters]` - odstrani lik na določeni poziciji.

`clear <character name> [additional parameters]` - odstrani lik z določenim imenom.

**Parametri**

* **position** - _obvezno_. The onscreen position of the character to clear. Can be "left", "right" or "center".
* **character name** - _obvezno_. The name of the character to clear. Must correspond with a name of a character currently on screen.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.
* **fade** - _neobvezno_. Specifies the fade-out duration for the background/character. Format: `fade x`, x being the duration in miliseconds. If not specified, the disappearance will be instant (no fade-out)

## Play
Plays a sound effect, song or video.

**Struktura:**

`play <sound/song/video name> <volume> [dodatni parametri]`

**Parametri**

* **sound/song/video name** - _obvezno_. The name of the sound, song or video to be played. If multiple different elements have the same name, the sound effect takes precedence.
* **volume** - _neobvezno_. The volume to play the sound/music/video at. The range is `0.0` to `1.0`. If not specified, the sound/music/video will be played at full volume. This volume is multiplied by the user specified volume in the options.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.
* **repeat** - _neobvezno_. The game will repeat the sound/music until manually stopped in script. Can not be used on videos.
* **progress** - _neobvezno_. The game will still allow the player to progress through the script by clicking when the video is playing in the background. Only applicable when playing video.
* **hide** - _optional_. The user interface will hide when the video plays, and reappear after the video ends. If you hide the UI manually before or during the video, it will not reappear at the end.

## Stop
Stops a sound effect, background music or both.

**Struktura:**

`stop sound [dodatni parametri]` - Stops the current sound effect.

`stop music [dodatni parametri]` - Stops the background music.

`stop video [dodatni parametri]` - Ustavi trenutni video.

`stop [dodatni parametri]` - Stops both the current sound effect and the background music.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.

## Ui
Hides or shows the game user interface (the character names, lines, borders and buttons). Often used before showing video, as the game does not hide the UI by default. This same effect can be triggered by the player by right clicking on the game window.

**Struktura:**

`ui hide [dodatni parametri]` - Hides the UI.

`ui show [dodatni parametri]` - Shows the UI.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.

## Save
Shrani igro v prostor za samodejno shranjevanje.

**Struktura:**

`save`