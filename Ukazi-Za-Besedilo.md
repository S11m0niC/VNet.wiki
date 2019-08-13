Vsi ukazi za besedilo so v resnici variacije istega ukaza. Če se vrstica skripte ne začne z ključno besedo, bo obravnavana kot ukaz za besedilo.

Za prikaz besedila je več možnosti:

## Misli glavnega lika
Prikaže tekst kot misli glavnega lika, torej besedilo, ki ni govorjeno na glas. Če je nastavljeno ime glavnega lika, bo prikazano nad besedilom. Narekovajev okoli besedila ni.

**Struktura:**

`<ime glavnega lika> <"besedilo"> thought`

**Parametri:**
* **ime glavnega lika** - _obvezno_. Trenutno ime glavnega lika. Lahko zamenjano z "PC", kot okrajšava in za like brez imena.
* **besedilo** - _obvezno_. Besedilo, ki bo prikazano v območju za tekst.

## Govor glavnega lika
Prikaže tekst kot govor glavnega lika. Če je nastavljeno ime glavnega lika, bo prikazano nad besedilom.

**Struktura:**

`<ime glavnega lika> <"besedilo">`

**Parametri:**
* **ime glavnega lika** - _obvezno_. Trenutno ime glavnega lika. Lahko zamenjano z "PC", kot okrajšava in za like brez imena.
* **besedilo** - _obvezno_. Besedilo, ki bo prikazano v območju za tekst.

## Govor neznanih likov
Za govor neznanih likov (likov, ki niso bili ustvarjeni v skripti). Njihova imena niso pobarvana. Če ime lika ni podano tukaj, je to enako govoru glavnega lika.

**Struktura:**

`<"ime"> <"besedilo">`

**Parametri:**
* **ime** - _obvezno_. Ime lika. Narekovaji so obvezni, lahko so prazni za neimenovane like ("").
* **besedilo** - _obvezno_. Besedilo, ki bo prikazano v območju za tekst.


## Govor znanih likov
Za govor znanih (deklariranih v skripti) likov. Njihovo ime bo pobarvano.

**Struktura:**

`<ime lika> <"besedilo">`

`<okrajšava lika> <"besedilo">`

**Parametri:**
* **ime lika** - _obvezno_. Ime lika. Mora ustrezati liku, ustvarjenemu v igri. Bo pobarvano na barvo lika.
* **okrajšava lika** - _obvezno_. Lahko uporabimo namesto polnega imena. Mora biti prej nastavljeno.
* **besedilo** - _obvezno_. Besedilo, ki bo prikazano v območju za tekst.