# Satefoute wiki

Dobrodošli na našem wiki repozitoriju. Na tej strani lahko vidite projektne specifikacije.

## 1) Uvod

### 1.1) Namen projekta

Glavni namen našega projekta je omogočiti uporabnikom, da pridobijo vpogled v podatke o prometnih nesrečah v Mariboru na različne načine ter izkoristijo te informacije za izogibanje nevarnim območjem in aktualnim nesrečam. Želimo, da uporabniki bolje razumejo in si lažje vizualizirajo podatke o prometnih nesrečah, zato jih bomo predstavili s pomočjo statističnih grafov in geografsko prikazali na zemljevidu.

### 1.2) Ciljni uporabniki

Naša rešitev bo najbolj uporabna za ljudi, ki so vsak dan na cesti in se želijo izogniti kriznim odsekom in trenutnim nesrečam. Prav tako bo uporabna za ljudi, ki načrtujejo infrastrukturo cest, saj si bodo lahko ogladali, na katerih odsekih se pojavi največje število nesreč glede na število avtov, ki ta odsek prečka, nato lahko odsek po potrebi spremenijo. Kot zanimivosti pa lahko pridobljeni podatki o nesrečah in odsekih služijo vsem uporabnikom, ne glede na to, kako pogosto so na cesti.

### 1.3) Pričakovana uporaba

Predstavljenih imamo pet primerov uporabe naše aplikacije.

1) Kot uporabnik želim imeti pregled nad statistiko o prometnih nesrečah, ki so se v preteklosti dogajale na izbrani lokaciji. Podatki naj bodo predstavljeni v obliki grafov. To vključuje statistiko o tem, kdo povzroča največ nesreč, kakšni so rezultati teh nesreč (samo materialna škoda, poškodbe, smrtne žrtve) in kakšne so okoliščine prometnih nesreč. S temi podatki bi lahko povečali nivo pazljivosti na cesti ob podobnih situacijah, kot takrat, ko so se zgodile nesreče.

2) Kot uporabnik želim imeti na mapi pregled nad kriznimi odseki glede na statistiko iz preteklih let. Želim imeti možnost dodajati različne parametre/okoliščine (npr. megla, spolzka cesta, ura 16.00) in dobiti povratno informacijo o tem, kako nevarne so te razmere in katere lokacije so krizne glede na te okoliščine. S tem želim imeti možnost oceniti ter simulirati nevarnost razmer.

3) Kot načrtovalec cest bi želel videti krizna območja na mapi. Če bi bilo katero območje (morda kakšno nepregledno križišče) še posebej kritično, bi lahko predlagal določene spremembe na tistem odseku (npr. sprememba prometnega režima).

4) Kot uporabnik želim imeti možnost, da vnesem lokaciji A in B, nakar aplikacija predlaga najbolj varno in smiselno pot glede na trenutne vremenske razmere in okoliščine. To je nadgradnja točke 2, in sicer da ne želim sam planirati poti, ampak želim imeti možnost, da mi aplikacija predlaga najboljšo pot glede na izbrane kriterije.

5) Kot uporabnik želim imeti pregled nad trenutnimi prometnimi nesrečami. Prav tako želim imeti možnost vnosa nesreče v aplikacijo. Želim se učinkovito izogniti trenutnim prometnim nesrečam, ki so na cesti.

## 2) Opis rešitve

Naša rešitev bo spletna aplikacija. Najprej bomo pridobili podatke in jih vnesli v podatkovno bazo. Nato bomo naredili še spletno storitev (API) in spletni vmesnik. API bo povezan z bazo in bo odgovoren za dovajanje podatkov vmesniku in izračun statistik, ki jih bodo grafi potrebovali. Spletni vmesnik pa bo tisti, s katerim bo uporabnik delal. Uporabniške zahteve bomo izpolnili na sledeč način:

1) Grafi - API bo računal potrebne podatke, na vmesniku pa bomo uporabili knjižnico chart.js za prikaz grafov
2 in 3) Zemljevid - API bo posredoval podatke vmesniku, uporabili pa bomo knjižnico leaflet.js za prikaz nesreč na karti
4) Izračun poti - uporabili bomo knjižnico leaflet-routing-machine
5) Trenutne nesreče - to bomo implementirali s pomočjo spletnih vtičev. Prikaz teh nesreč na zemljevidu pa bomo spet naredili z leaflet.js knjižnico.

## 3) Funkcionalne zahteve projekta