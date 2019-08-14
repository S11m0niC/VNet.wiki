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
* **fade** - _neobvezno_. Določi trajanje "fade-in" animacije za ozadje/lik. Format: `fade x`, x je trajanje v milisekundah. Če ni podano, se bo ozadje/lik pojavilo v trenutku, brez animacije.

## Clear
Za brisanje ozadja/lika z zaslona.

**Struktura:**

`clear background [additional parameters]` - odstrani ozadje.

`clear [additional parameters]` - odstrani vse like.

`clear <položaj> [additional parameters]` - odstrani lik na določenem položaju.

`clear <ime lika> [additional parameters]` - odstrani lik z določenim imenom.

**Parametri**

* **položaj** - _obvezno_. Položaj na zaslonu, ki ga želimo izprazniti. Lahko je "left" (levo), "center" (sredina) ali "right" (desno).
* **ime lika** - _obvezno_. Ime lika, ki ga želimo izbrisati. Mora ustrezati imenu enega izmed likov na zaslonu.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.
* **fade** - _neobvezno_. Določi trajanje "fade-out" animacije za ozadje/lik. Format: `fade x`, x je trajanje v milisekundah. Če ni podano, bo ozadje/lik izginil v trenutku, brez animacije.

## Play
Predvaja zvočni efekt, glasbo ali video.

**Struktura:**

`play <ime zvoka/pesmi/videa> <glasnost> [dodatni parametri]`

**Parametri**

* **ime zvoka/pesmi/videa** - _obvezno_. Ime zvoka/pesmi/videa, ki bo predvajan.
* **volume** - _neobvezno_. Glasnost, s katero se bo predvajal omenjena medijska vsebina. Podpira vrednosti med 0.0 in 1.0. Ta vrednost je pomnožena z glasnostjo, katero je izbral uporabnik v nastavitvah (upošteva nastavitev za glasnost zvoka).

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.
* **repeat** - _neobvezno_. Igra bo ponavljala zvok/pesem, dokler ne bo ročno ustavljen v skripti. Ne deluje na videih.
* **progress** - _neobvezno_. Igra bo dovolila uporabniške vhode in s tem nadaljevanje skozi igro. Deluje samo na videih.
* **hide** - _neobvezno_. Uporabniški vmesnik se bo skril ob predvajanju videa, ter ponovno pojavil s koncem videa. Če je bil vmesnik ročno skrit pred/med videom, se ne bo pojavil.

## Stop
Ustavi zvočni efekt, glasbo ali video.

**Struktura:**

`stop sound [dodatni parametri]` - Ustavi trenutni zvočni efekt.

`stop music [dodatni parametri]` - Ustavi trenutno glasbo.

`stop video [dodatni parametri]` - Ustavi trenutni video.

`stop [dodatni parametri]` - Ustavi tako zvočni efekt kot glasbo.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.

## Ui
Skrije ali prikaže uporabniški vmesnik (imena likov, besedilo, okvirji in gumbi). Pogosto uporabljeno pred prikazovanjem videa, saj privzeto igra ne skrije teh elementov. Enak efekt lahko sproši igralec z desnim klikom na okno med igro.

**Struktura:**

`ui hide [dodatni parametri]` - skrije uporabniški vmesnik.

`ui show [dodatni parametri]` - prikaže uporabniški vmesnik.

**Dodatni parametri**

* **pause** - _neobvezno_. Igra ne bo samodejno izvedla naslednje vrstice v skripti.

## Save
Shrani igro v prostor za samodejno shranjevanje.

**Struktura:**

`save`

## End
Konča igro in vrne igralca na glavni meni.

**Struktura:**

`end`