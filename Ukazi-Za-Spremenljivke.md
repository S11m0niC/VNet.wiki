Ukazi za spremenljivke sodijo med igralne ukaze. Tukaj so združeni ločeno od ostalih, saj so si kontekstno zelo podobni med sabo - vsi manipulirajo spremenljivke.

Za več informacij o spremenljivkah glej stran [spremenljivke](https://github.com/S11m0niC/VNet/wiki/Spremenljivke).

Seznam ukazov za spremenljivke:

## Int
Ustvari int spremenljivko.

**Struktura:**

`int <ime> <vrednost>`

**Parametri**

* **ime** - obvezno. Ime spremenljivke.
* **vrednost** - obvezno. Začetna vrednost spremenljivke. Mora biti celo število.

## Bool
Ustvari bool spremenljivko.

**Struktura:**

`bool <ime> <vrednost>`

**Parametri**

* **ime** - obvezno. Ime spremenljivke.
* **vrednost** - obvezno. Začetna vrednost spremenljivke. Lahko je "true" ali "false".

## Add
Doda število obstoječi int spremenljivki.

**Struktura:**

`add <ime> <vrednost>`

**Parametri**

* **ime** - obvezno. Ime int spremenljivke.
* **vrednost** - obvezno. Vrednost, ki se naj doda spremenljivki. Mora biti celo število.

## Subtract
Odšteje vrednost od int spremenljivke.

**Struktura:**

`subtract <ime> <vrednost>`

**Parametri**

* **ime** - obvezno. Ime int spremenljivke.
* **vrednost** - obvezno. Vrednost, ki se naj odšteje od spremenljivke. Mora biti celo število.

## Set
Postavi int ali bool spremenljivko na določeno vrednost.

**Struktura:**

`set <ime> <vrednost>`

**Parametri**

* **ime** - obvezno. Ime spremenljivke.
* **vrednost** - obvezno. Vrednost, na katero se naj nastavi spremenljivko. Za integerje mora biti vrednost celo število, za booleane mora biti vrednost beseda "true" ali "false".

## If
Preveri, če je int spremenljivka enaka/večja/manjša od določene vrednosti, ali če je bool spremenljivka v določenem stanju. Če je, skoči na podano oznako. 

**Struktura:**

`if <ime> = <vrednost> <ime oznake>` - skoči če je spremenljivka enaka določeni vrednosti. 

`if <ime> > <vrednost> <ime oznake>` - skoči če je int manjši od določene vrednosti.

`if <ime> < <vrednost> <ime oznake>` - skoči če je int večji od določene vrednosti.

**Parametri:**

* **ime** - obvezno. Ime spremenljivke, katero primerja.
* **vrednost** - obvezno. Vrednosti, s katero se spremenljivko primerja. Za int mora biti to celo število, za bool mora biti to beseda "true" ali "false".
* **ime oznake** - obvezno. Ime oznake, na katero skoči, če je primerjava resnična.