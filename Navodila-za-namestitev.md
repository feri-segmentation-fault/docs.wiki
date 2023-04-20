# Namestitev lokalne spletne aplikacije

Preveri, da so nameščena sledeča orodja: `git`, `npm`, `node`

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


# Namestitev z Docker