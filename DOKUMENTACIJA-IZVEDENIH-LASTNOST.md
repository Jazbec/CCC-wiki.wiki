# Podopravilo: Implementacija prepoznavanja zvočnega ukaza

### Namena implementacije:
Omogočiti prepoznavanje zvočnih ukazov voznika za upravljanje glasbe med vožnjo.

### Način implementacije:
* Zajem zvočnega signala:

Uporaba mikrofona za zajem zvočnega signala v avtomobilu.
Uporaba knjižnice sounddevice v Pythonu za zajem zvočnih podatkov.

* Pretvorba zvočnega signala v spektrogram:

Uporaba knjižnice Librosa za pretvorbo zvočnega signala v spektrogram.
Nastavitev velikosti in ločljivosti spektrograma (291x111)

* Učenje konvolucijske nevronske mreže:

Uporaba knjižnice PyTorch za izgradnjo konvolucijske nevronske mreže.
Uporaba ustrezne arhitekture CNN za prepoznavanje zvočnih ukazov.
Uporaba spektrogramov z označenimi ukazi za izobraževanje mreže.
Sestava mreže iz: Konvolucijski nivo, ReLu, Pooling nivo in Linearni nivo.

* Prepoznavanje zvočnih ukazov:

Zajem spektrograma iz vhodnega zvočnega signala.
Uporaba izobražene nevronske mreže za prepoznavanje spektrogramov zvočnih ukazov.
Ujemanje prepoznanega ukaza z definiranimi ukazi za upravljanje glasbe.

* Izvedba ukaza:

Glede na prepoznani ukaz izvedba ustrezne akcije za upravljanje glasbenega sistema.
Na primer, če je prepoznani ukaz "zvišaj glasnost", se zviša glasnost glasbenega sistema.

# Podopravilo: Implementacija prepoznavanja prometnih znakov

### Namena implementacije:
Omogočiti zaznavanje in prepoznavanje prometnih znakov med vožnjo.

### Način implementacije:

* Zajem slik iz avtomobilske kamere:

Uporaba primerne kamere za zajem slik ceste med vožnjo.
Uporaba ustrezne knjižnice (na primer OpenCV) za zajem slik.

* Uporaba modela YOLOv5 za prepoznavanje prometnih znakov:

Uporaba knjižnice PyTorch in modela YOLOv5 za prepoznavanje objektov na slikah.
Izbor ustrezne utežene konfiguracije modela, ki je bila izobražena za prepoznavanje prometnih znakov.

* Zaznavanje in prepoznavanje prometnih znakov:

Obdelava zajetih slik s pomočjo modela YOLOv5 za prepoznavanje objektov.
Identifikacija prometnih znakov na podlagi prepoznanih objektov in ujemanja z znaki v prednastavljeni bazi podatkov.

* Prikaz prometnih znakov vozniku:

Priprava sporočil z opisom prepoznanih prometnih znakov.
Prikaz sporočil vozniku v avtomobilu na primeren način, na primer preko zaslona ali zvočnega opozorila.

Način uporabe:

Sistem neprekinjeno zajema slike ceste s kamero.
Zajete slike se obdelajo s pomočjo modela YOLOv5 za prepoznavanje prometnih znakov.
Če se zazna prometni znak, se prikaže ustrezno sporočilo z opisom znaka vozniku.
Voznik je tako obveščen o prisotnosti in vrsti prometnega znaka.
