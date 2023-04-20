## Namestitev lokalne spletne aplikacije

Osnovna potrebna orodja: `git`, `npm`, `node`

<br>

Koda za spletno aplikacijo se nahaja na [https://github.com/feri-segmentation-fault/saferoute-webapp](https://github.com/feri-segmentation-fault/saferoute-webapp). Prenos repozitorija:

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

> Opozorilo: če vidiš napake in uporabljaš NodeJS verzijo večjo od v16, bo `$ npm audit fix --force` odpravil napake. Nato pa ponovno poskusi zgornje ukaze.

<br>

```sh
$ npm start
```

Po še zadnjem ukazu, se bo spletna stran pojavila na [http://localhost:4200/](http://localhost:4200/).

<br>

---


## Namestitev z Docker