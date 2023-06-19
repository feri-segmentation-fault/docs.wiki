Tukaj imamo dokumentacijo nekaterih ključnih lastnosti aplikacije. Opisane so lastnosti in njihova implementacija.

## 1) Uporabniki

V spletni storitvi imamo implementirano registracijo (**/login**) in prijavo (**/register**) uporabnikov, na spletnem vmesniku pa imamo implementirana vmesnika za prijavo iz registracijo. _(DT-105)_

![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/91bbcfbd-a8ea-44de-9d95-cf4d2dc3ebfe)
![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/ffae4196-8c99-4e0d-b9f0-1d807b33fce0)

Za implementacijo smo uporabili **bcrypt** in **JWT žetone**.

Ko se uporabnik registrira, njegovo geslo zašifriramo shranimo v podatkovno bazo. Ko se prijavi, pravilnost prijave preverimo s funkcijo **bcrypt.compare**. Tako dosežemo, da so gesla zašifrirana.

Ko se uporabnik prijavi, se ustvari JWT žeton _(DT-41)_. Ta se pošlje nazaj odjemalcu preko cookies in ob vsaki nadaljni akciji uporabnika se uporabi njegov JWT žeton. V ta žeton pa shranimo udi podatek o tem, ali je uporabnik administrator. Če ni, potem mu ne dovolimo, da izvaja akcije, ki spreminjajo naše podatke (POST/UPDATE/DELETE).

## 2) Prikaz nesreč na zemljevidu _(DT-92)_

Implementirali smo zemljevid, ki prikazuje podatke o prometnih nesrečah na uporabniškem vmesniku, s ciljem vizualnega prikaza prometnih nesreč v Mariboru. Uporabniki lahko na zemljevidu vidijo, katera območja v Mariboru so bolj izpostavljena prometnim nesrečam.

Za implementacijo zemljevida smo uporabili knjižnico [Leaflet](https://leafletjs.com/). Vsakič, ko naložimo stran uporabniškega vmesnika na kateri je tudi zemljevid, se ta inicalizira. Prvotno nastavimo sredino pogleda na Maribor in dodamo "tileLayer", ki zagotavlja ozdaje zemljevida. Zemljevidu smo implementirali tudi dodatne funkcionalnosti, te so celozaslonski način, prikaz koordinat miške nad zemljevidom (latitude in longitude) ter "titeLayers" za hibridni, satelitski in GoogleMaps način prikaza ozadja.

Nesreče smo na zemljevid dodali v obliki marker cluster groups s pomočjo knjižnice [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) in kot posamezne markerje, ki se razlikujejo glede na tip prometne nesreče. Uporabniku se ob levem kliku na "marker cluser group" na zemljevidu prikaže več nesreč v njegovem območju, ob levem kliku na marker se prikaže pojavno okno (popup) z dodatnimi informacijami o posamezni nesreči.

Prikazu nesreč smo dodali možnost filtriranja po letu, vremenu in tipu nesreče. Uporabniku omogočamo vse tri naštete vrste filtriranje, z namenom, da na zemljevidu prikaže le njemu zeželjene oz. specifične nesreče. _(DT-99)_

```js
export function FilterByAccidentType(accidents: Accident[], accidentType: string[]): Accident[] {
  if (accidentType.length === 0) {
    return accidents;
  }
  return accidents.filter(accident => accidentType.includes(accident.accidentType));
}

export function FilterByWeatherCondition(accidents: Accident[], weatherStatus: string[]): Accident[] {
  if (weatherStatus.length === 0) {
    return accidents;
  }
  return accidents.filter(accident => weatherStatus.includes(accident.weatherStatus));
}
```

## 3) Statistika in grafi _(DT-98)_

Za potrebe statistike smo na spletni storitvi dodali poti, ki vračajo statistične podatke. Ti so naslednji:

### /weather-stats/temperature

Statistika nam pove, kakšne so bile temperature ob prometnih nesrečah. Ker je nesreč v bazi več kot 22.000, ne moremo delati teh kalkulacij vsakič, ko uporabnik želi imeti graf. Zato smo naredili še eno tabelo v bazi in te kalkulacije naredili samo enkrat. S tem smo dosegli, da se informacije na spletni vmesnik prenesejo zelo hitro.

### /common-stats/per-year

Statistika nam pove, koliko nesreč se zgodi letno. Podobno kot za temperaturo smo tudi tu naredili novo tabelo, iz katere potem samo dobimo informacije in jih pošljemo našemu spletnemu vmesniku.

### /common-stats/alcohol

Statistika nam pove, koliko povzročiteljev prometnih nesreč je bilo pod vplivom alkohola. Implementirana je s pomočjo COUNT stavka v SQL (presštejemo vse, ki so povzročitelji in so bili pod vplivom ter tiste, ki niso bili pod vplivom).

### /common-stats/gender

Statistika nam pove, koliko nesreč povzroči posamezen spol. Implementirana je s pomočjo COUNT, na podoben način kot statistika za voznike pod vplivom alkohola.

### statGenerator

Pri naslednjih statistikah je postopek pridobivanja podatkov enak. To so podatki, ki jih imamo v bazi shranjene kot tuje ključe, ki referencirajo tabelo, kjer so vse možne vredonsti za to polje. Postopek je torej prešteti koliko podatkov je v bazi za vsako izmed možnih vrednosti. Napisali smo generično funkcijo statGenerator, ki kot argumente prejme ime tabele, ki ima vse možne vrednosti, ime tabele, v kateri so podatki in polje, za katerega želimo dobiti podatke. Funkcija ustvari prazen objekt, gre skozi vse možne vrednosti, za vsako izvede COUNT in s podatki sproti napolni objekt.

```js
const statGenerator = (tableName, from, property, req, res) => {
  let final = {}
  let done = 0
  try {
    conn.query(`SELECT * FROM ${tableName}`, (err, response) => {
      response.forEach(stat => {
        conn.query(`SELECT COUNT(*) AS count FROM ${from} WHERE ${property}=?`, [stat.id], (err, countRes) => {
          final[`${stat.name}`] = countRes[0].count
          done++
          if (done === response.length) {
            return res.json(final)
          }
        })
      })
    })
  } catch (err) {
    console.log(err)
  }
}
```
Statistike, ki jih dobimo na tak način, so:

* /weather-stats/status (OBLAČNO, JASNO...)
* /common-stats/traffic-status (GOST, REDEK...)
* /common-stats/cause (NEPRILAGOJENA HITROST, NEPRAVILNO PREHITEVANJE...)
* /common-stats/harm (BREZ POŠKODB, LAŽJA POŠKODBA...)
* /common-stats/classification (Z MATERIALNO ŠKODO, S HUDO TELESNO POŠKODBO...)
* /common-stats/road-type (AVTOCESTA, HITRA CESTA...)
* /common-stats/road-status (SUHO, MOKRO...)

Na spletnem vmesniku pa smo naredili grafe, ki prikazujejo te podatke. To smo naredili s pomočjo knjižnice **chart.js**. Naredili smo generično chart komponento, ki mora prejeti le ime povezave na spletno storitev in tip grafa, nato pa zgenerira graf. Imamo tri tipe grafov - stolpični, črtni in tortni. Grafe lahko filtriramo glede na ime in tip grafa.

![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/a5a53621-0f01-4399-abcd-352963ddb3d0)
![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/c213b502-6f8c-4bcc-b43a-c5ee99efe4f1)


## 4) Realnočasovni prikaz nesreč

### Prikaz _(DT-109)_

Na spletnem vmesniku imamo vmesnik, kjer lahko uporabnik objavi nesrečo. Pri tem mora podati tip nesreče, nek opis in pa kraj, ki ga izbere na zemljevidu. V podatkovno bazo poleg tega shranjujemo _(DT-113)_ še čas in prikazujemo le relevantne nesreče (nesreče, ki so bile objavljene 24 ur nazaj ali manj). Uporabnik pa tudi vidi čas nesreče.

![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/2aa4c687-f92c-4c13-ab15-d6d8a2880926)

### Vtiči _(DT-108)_

Realnočasovne nesreče imamo v podatkovni bazi ločene od nesreč, ki smo jih dobili za preteklost. Za implementacijo smo uporabili spletne vtiče (DT-108):

* listen - ta vtič nam omogoči, da se nov odjemalec poveže na in se s tem na nek način naroči na to, da bo prejemal realnočasovne novice v primeru nesreč. Njegov id shranimo v polje vseh id-jev odjemalcev.

* post-new - ko odjemalec pošlje nesrečo preko tega vtiča, moramo preko vtiča new-accident obvestimo vse ostale odjemalce.

* new-accident - vtič, ki ga sprejemamo na spletnem vmesniku in prenaša podatke o nesreči. To nesrečo nato prikažemo skupaj z ostalimi nesrečami.


## 5) Planiranje poti _(DT-104)_

Implementirali smo funkcionalnost planiranja poti, ki uporablja zemljevid, na katerem so prikazane tudi aktualne prometne nesreče v Mariboru. Uporabniki lahko pregledajo optimalno pot in vidijo, ali so na poti zabeležene prometne nesreče. V takem primeru lahko pričakujejo zastoje in se odločijo za alternativno pot.

Uporabniku smo omogočili izbiro poti, tako da smo zemljevidu dodali novo funkcinalnost, ki zečetne in končne točko poti s levima klikoma na zemljevid. Za prikaz poti smo uporabili knjižnico [leaflet routing machine](https://github.com/perliedman/leaflet-routing-machine), ta uporabniku izriše pot od začetne do konče točke ter zagotovi navodila za potovanje, med temi sta tudi čas in dolžina poti.

![route_example](https://github.com/feri-segmentation-fault/docs/assets/99204980/7a6fb2c1-7750-44cb-ba63-2db15d607766)