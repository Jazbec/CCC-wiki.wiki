# ## Opredelitev namena študentskega projekta:
Namen študentskega projekta je razviti sistem za prepoznavo glasovnih ukazov v slovenščini, namenjen upravljanju glasbe v avtomobilu. Projekt je namenjen voznikom, ki želijo preprosto in intuitivno upravljati glasbeno predvajanje med vožnjo, brez potrebe po ročnem upravljanju avtoradia ali uporabi drugih fizičnih kontrolnih elementov.

## Skupine uporabnikov in njihove potrebe:

Vozniki: Vozniki želijo enostavno upravljati glasbo v avtomobilu, medtem ko se osredotočajo na vožnjo. Želijo imeti možnost hitro in natančno izdajati ukaze za predvajanje, pavzo, spremembo skladbe ali prilagajanje glasnosti, ne da bi se morali odmakniti od volana ali osredotočiti na druge kontrolne elemente.

# Opis rešitve:
Projekt bo uporabljal konvolucijsko nevronsko mrežo (CNN), implementirano s pomočjo knjižnice PyTorch, za prepoznavo glasovnih ukazov. Rešitev temelji na obdelavi zvočnih posnetkov glasovnih ukazov, ki jih izgovorijo vozniki, in nato klasifikaciji teh ukazov v eno od petih možnih kategorij: predvajanje, pavza, naslednja skladba, prejšnja skladba, prilagajanje glasnosti.

Celoten sistem bo sestavljen iz več korakov:

Zbiranje podatkov: Zvočni posnetki glasovnih ukazov v slovenščini bodo zbrani in označeni za učenje modela.
Priprava podatkov: Zvočni posnetki bodo obdelani in pretvorjeni v ustrezno obliko za učenje nevronske mreže.
Učenje modela: Konvolucijska nevronsko mreža bo naučena prepoznavati različne glasovne ukaze na podlagi zbirke podatkov.
Uporaba modela: Končni model bo integriran v avtomobilski sistem za upravljanje glasbe, kjer bo sprejemal zvočne posnetke ukazov voznika in izvajal ustrezne akcije glede na prepoznane ukaze.
# Funkcionalne zahteve projekta:

Zbiranje podatkov:
Sposobnost snemanja glasovnih ukazov voznikov v slovenščini.
Shranjevanje zvočnih posnetkov z ustrezno označbo za vsak ukaz.
Priprava podatkov:
Pretvorba zvočnih posnetkov v ustrezno