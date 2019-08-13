V VNet skriptnem jeziku obstajata dve vrsti ukazov - [nastavitveni ukazi](https://github.com/S11m0niC/VNet/wiki/Nastavitveni-Ukazi), ki se izvedejo med zagonom, ter [igralni ukazi](https://github.com/S11m0niC/VNet/wiki/Ukazi-V-Igri), ki se izvajajo med igro.

Igra bo ob zagonu preletela vaše skripte in izvedla vse nastavitvene ukaze. Ti ukazi vljučujejo kreacijo likov, slik, zvokov itd., nastavitev ozadja in glasbe v glavnem meniku, ter druge ukaze, ki nimajo vpliva med igro.

Prvi ukaz v skripti "game.vnets", ki ni nastavitven, je začetna točka igre. Ob zagonu igre z glavnega menija bo program začel izvajati igralne ukaze od te vrstice naprej. Nastavitvene ukaze bo med igro ignoriral, saj so se že izvedli med nalaganjem.

Določeni ukazi so lahko obenem nastavitveni in igralni, ter se izvedejo tako ob zagonu kot med igro.