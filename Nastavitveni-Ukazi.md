Nastavitveni ukazi se izvedejo ob zagonu (med prikazom začetnega zaslona). Kot taki se ne morejo uporabljati med tem, ko igra teče. Ob zagonu se izvedejo vsi taki ukazi, tudi če se nahajajo med ali za igralnimi.

Seznam nastavitvenih ukazov:

## Include
Z njim vključite druge skripte v svojo igro (druge .vnets datoteke). Te skripte lahko vsebujejo tako nastavitvene kot igralne ukaze - nastavitveni se izvedejo ob zagonu, do igralnih pa pridete z uporabo oznak in skokov. Igra se ne more začeti iz vključene skripte - prvi igralni ukaz mora biti v "game.vnets".

**Struktura:**

`include <lokacija skripte>`

**Parametri**

* **lokacija skripte** - _obvezno_. Relativna pot skripte na disku (primer: .\scripts\xx.vnets)


## Label
Za tvorbo oznake.

**Struktura:**

`label <ime>`

**Parametri**

* **ime** - _obvezno_. Ime oznake.


## Character
Za kreacijo novega lika ali določanje okrajšave za lik.

**Struktura:**

`character <ime> <ime razpoloženja> <pot>` - Kreacija lika.

`character <ime> abbreviation <okrajšava>` - Določanje okrajšave lika.

`character <ime> height <višina>` - Uredi velikost lika. Določa velikost glede na višino okna; vrednost 1 pomeni lik točno višine okna.

`character <ime> horizontalOffset <odmik>` - Uredi vodoravni odmik lika od normalne pozicije. Vrednost v pikslih.

`character <ime> verticalOffset <odmik>` - Uredi navpični odmik lika od normalne pozicije. Vrednost v pikslih.

**Parametri**

* **ime** - _obvezno_. Ime lika.
* **ime razpoloženja** - _neobvezno_. Ime razpoloženja. Če ni podano, podana pa je pot do slike, bo ustvarjeno "default" razpoloženje.
* **pot** - _neobvezno_. Relativna pot do slike za željeno razpoloženje. Če ni podana, ne bo ustvarjeno nobeno razpoloženje/slika.
* **okrajšava** - _obvezno_. Željena okrajšava za lik.
* **višina** - _obvezno_. Faktor višine lika. Decimalna vrednost, večja od 0.
* **odmik** - _obvezno_. Vrednost odmika v pikslih. Lahko je manjša od nič. Velike vrednosti lahko povzročijo, da se lik prikaže izven zaslona.

## Color
Za dodajanje barve liku. Barva se uporablja za barvanje imena in/ali obrobe teksta, ko lik govori. Barva je podana v RGB formatu (rdeča, zelena, modra)

**Struktura:**

`color <ime lika> <R komponenta> <G komponenta> <B komponenta>`

**Parametri**

* **ime lika** - _obvezno_. Ime lika, kateremu spreminjamo barvo.
* **R komponenta** - _obvezno_. Vrednost rdeče komponente barve (0-255).
* **G komponenta** - _obvezno_. Vrednost zelene komponente barve (0-255).
* **B komponenta** - _obvezno_. Vrednost modre komponente barve (0-255).

## Image
Za kreiranje ozadij ter dodajanje slik obstoječim likom - odvisno od oblike ukaza.

**Struktura:**

`image <ime> <pot>`

`image <ime lika> <ime razpoloženja> <pot>`

**Parametri**

* **ime** - _obvezno_. Ime ustvarjenega ozadja.
* **pot** - _obvezno_. Relativna pot do slike.
* **ime lika** - _obvezno_. Ime lika, kateremu dodajamo ozadje.
* **ime razpoloženja** - _obvezno_. Ime razpoloženja, katero dodajamo.

## Sound
Za kreacijo zvočnih efektov.

**Struktura:**

`sound <ime> <pot>`

**Parametri**

* **ime** - _obvezno_. Ime nastalega zvoka.
* **pot** - _obvezno_. Relativna pot do zvočne datoteke.

## Music
Za kreacijo glasbe za ozadje.

**Struktura:**

`music <ime> <pot>`

**Parametri**

* **ime** - _obvezno_. Ime nastale pesmi.
* **pot** - _obvezno_. Relativna pot do zvočne datoteke.

## Video
Za kreacijo videa.

**Struktura:**

`video <ime> <pot>`

**Parametri**

* **ime** - _obvezno_. Ime nastalega videa.
* **pot** - _obvezno_. Relativna pot do video datoteke.

## Choice
Za ustvarjanje in urejanje izbir. Učinek odvisen od formata ukaza.

**Struktura:**

`choice create <ime izbire>`

`choice <ime izbire> set text <besedilo izbire>`

`choice <ime izbire> add <besedilo možnosti> <ciljna oznaka>`

**Parametri**

* **ime izbire** - _obvezno_. Ime izbire za kreacijo ali urejanje.
* **besedilo izbire** - _obvezno_. Besedilo prikazano v okvirju za tekst, ko je prikazana izbira.
* **besedilo možnosti** - _obvezno_. Besedilo prikazano v gumbu za specifično možnost.
* **ciljna oznaka** - _obvezno_. Ime oznake, na katero bo skočila skripta.

## Font
Nastavi pisavo za igro. Nastavite lahko tri različne pisave; eno za uporabniški vmesnik (vključno z meniji in odločitvami), eno za imena likov ter eno za besedilo znotraj igre.

**Struktura:**

`font ui <ime pisave>` - nastavi pisavo za uporabniški vmesnik.

`font name <ime pisave>` - nastavi pisavo za imena likov.

`font text <ime pisave>` - nastavi pisavo za besedilo znotraj igre.

**Parametri**

* **ime pisave** - _obvezno_. Ime pisave. Igra trenutno podpira le pisave, vključene v operacijski sistem Windows. Če ime pisave ni veljavno ali prepoznano, pisava ostane enaka.

Naslednje: [Ukazi v igri](https://github.com/S11m0niC/VNet/wiki/Ukazi-V-Igri)