Oznake so glavna metoda za navigacijo po skripti. Koristne so za ločevanje delov zgodbe, skok v drug del skripte, izvajanje določenih akcij ob zadovoljitvi njihovih pogojev, implementacijo izbir in tako naprej.

Oznake se prav tako uporabljajo za povezovanje ločenih skriptnih datotek - skok do oznake v drugi skripti je enak skoku do oznake v trenutni.

See the [label](https://github.com/S11m0niC/VNet/wiki/Setup-Commands#label) page and the [jump](https://github.com/S11m0niC/VNet/wiki/Game-Commands#jump) page for more info on using labels.
Glej stran ukazov [label](https://github.com/S11m0niC/VNet/wiki/Nastavitveni-Ukazi#label) in [jump](https://github.com/S11m0niC/VNet/wiki/Ukazi-V-Igri#jump) za več informacij o uporabi. 

Sledi primer uporabe oznak in izbir za tvorbo interaktivne igre:

    Lik "Si hotel še kaj vprašati?"
    
    label OznakaIzbira
    choice create Izbira_1
    choice Izbira_1 set text "Rečem..."
    choice Izbira_1 add "Da, a lahko še enkrat pojasnite zadnji del?" OznakaPojasnite
    choice Izbira_1 add "*nič*" OznakaNic
    
    label OznakaPojasnite
    Lik "Seveda. bla bla ..."
    PC "Hvala! Zdaj mi je veliko bolj jasno!"
    Character "Ni problema. Zdaj pa nadaljujmo."
    jump OznakaNadaljuj
    
    label OznakaNic
    PC "Ne, vse je v redu."
    Character "Dobro, potem pa nadaljujmo."

    label OznakaNadaljuj
    ...