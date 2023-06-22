# Opredelitev namena študentskega projekta:

Namen tega študentskega projekta je ustvariti aplikacijo, ki pomaga vozniku med vožnjo s večanjem pozornosti na cesto in odstranjevanjem ročnih ukazov. Projekt je usmerjen v pomoč s prepoznavo prometnih znakov in opominjanjem voznika na le te ter s omogočanjem zvočnega upravljanja s glasbenim sistemom avtomobila.

# Opis rešitve:

Projekt je implementiran v programskem jeziku Python in uporablja naslednje tehnologije:

* PyTorch za prepoznavo zvoka s pomočjo konvolucijske nevronske mreže in spektrogramov.
YOLOv5 in OpenCV za prepoznavo prometnih znakov.
* Aplikacija je razdeljena na dva glavna podsistema: prepoznavo zvočnih ukazov in prepoznavo prometnih znakov.

## Prepoznavanje zvočnih ukazov:
Za prepoznavo zvoka se uporablja konvolucijska nevronska mreža, ki je bila učena na spektrogramih zvočnih ukazov.
Uporabnik lahko izvede enega od sedmih ukazov za upravljanje glasbe v avtomobilu v slovenščini.
Glede na prepoznani ukaz se izvede ustrezna akcija: zvišanje glasnosti, znižanje glasnosti, utišanje zvoka, predvajanje pesmi, premor predvajanja, nadaljevanje predvajanja ali preskok pesmi.

## Prepoznavanje prometnih znakov:
Uporablja se tehnologija YOLOv5 v kombinaciji z OpenCV za prepoznavo prometnih znakov na cesti.
Med vožnjo se izvaja neprekinjeno zaznavanje in prepoznavanje prometnih znakov.
Če se zazna prometni znak, se voznik opozori z ustrezno sporočilo.

# Funkcionalne zahteve projekta:

## Prepoznavanje zvočnih ukazov:
Prepoznava sedmih ukazov za upravljanje glasbe v avtomobilu v slovenščini.
* Izvedba ustrezne akcije glede na prepoznani ukaz. Podpira ukaze:
* Predvajaj pesmem.
* Zvišaj in znižaj glasnost.
* Utišaj.
* Ustavi (predvajanje).
* Nadaljuj.
* Preskoči.

## Prepoznavanje prometnih znakov:
Neprekinjeno zaznavanje in prepoznavanje prometnih znakov med vožnjo.
Opozorilo voznika o prisotnosti prometnih znakov.

## Sistemski zahtevi:
* Podpora za zvočno kartico.
* Podpora za krmiljenje glasbenega sistema avtomobila.
* Dovolj zmogljivosti za izvajanje konvolucijske nevronske mreže in prepoznavanje prometnih znakov v realnem času.
* Nameščene Python knjižnice PyTorch, YOLOv5 in OpenCV.
* Primeren mikrofon za zajem zvoka v avtomobilu.
* Primerna kamera za zajem cestnih slik v avtomobilu.