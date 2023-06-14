# Dostopanje prek spleta

Ker je naša rešitev spletna, ni potrebe, da se jo nalaga. Na voljo je na [povezavi](http://20.86.100.220:3080/#/). Če želite projekt namestiti lokalno, pa so spodaj navodila tudi za to.

# Prijava v sistem

Naša aplikacija sicer brez prijave omogoča vse, razen spreminjanja naših podatkov ali vnašanja prometnih nesreč. Če želite vnesti prometno nesrečo, se morate prijaviti. To naredite tako, da:

- kliknete ikono za meni v levem zgornjem kotu
- kliknete na register opcijo
- vnesete svoje podatke
- spet kliknite ikono za meni in izberite login 
- vnesite svoje podatke in boste prijavljeni v sistem

# Namestitev lokalne spletne aplikacije (2 načina)

## npm

Potrebna ukazna orodja: `git`, `npm`, `node`

<br>

Datoteke za spletno aplikacijo se nahajajo na [https://github.com/feri-segmentation-fault/saferoute-webapp](https://github.com/feri-segmentation-fault/saferoute-webapp). Prenos repozitorija:

```sh
$ git clone https://github.com/feri-segmentation-fault/saferoute-webapp
$ cd saferoute-webapp/
```

<br>

Namestitev vseh potrebnih paketov. Najprej Angular (web framework) nato pa vse ostale pakete določene v `package.json`. Potrebni ukazi:

```sh
$ npm install @angular/cli
$ npm install
```

> Opozorilo: če vidiš napake in uporabljaš NodeJS verzijo večjo od 16, bo `$ npm audit fix --force` odpravil napake. Nato pa ponovno zaženi zgornje ukaze.

<br>

```sh
$ npm start
```

Spletna stran je sedaj na voljo na [http://localhost:4200/](http://localhost:4200/)

<br>

---


## Docker

Potrebna ukazna orodja: `git`, `docker`, `buildx` (docker-buildx)

<br>

Dockerfile in preostale datoteke za spletno aplikacijo se nahajajo na [https://github.com/feri-segmentation-fault/saferoute-webapp](https://github.com/feri-segmentation-fault/saferoute-webapp). Prenos repozitorija:

```sh
$ git clone https://github.com/feri-segmentation-fault/saferoute-webapp
$ cd saferoute-webapp/
```

<br>

Zgradimo docker image:

```sh
$ docker build -t saferoute-webapp .
```

<br>

```sh
$ docker image ls
```

Izpišemo vse docker image. Preverimo, če vidimo `saferoute-webapp`.

<br>

Zagon v ozadju:

```sh
$ docker run -dp 4200:3080 saferoute-webapp
```

Sedaj je spletna stran na voljo na: [http://localhost:4200/](http://localhost:4200/)

<br>

Za ustavljanje docker image:

```sh
$ docker stop <id>
```

ID trenutnih docker procesov dobimo z: 

```sh
$ docker ps
```