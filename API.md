# Accidents

## Structure

Accident specifies an accident that happened and it contains the necessary information of what happened. Accident can contain zero or more participants. Participant is a person that was involved with the Accident, it specifies their age and if they were harmed.

_Example:_

```json
{
    "dateTime": "2022-01-04 08:00",
    "classification": "Z LAŽJO TELESNO POŠKODBO",
    "roadType": "NASELJE Z ULIČNIM SISTEMOM",
    "sectionId": "226",
    "accidentType": "OSTALO",
    "placeDescription": "AVTOBUSNA POSTAJA",
    "cause": "OSTALO",
    "trafficStatus": "TEKOČ (NORMALEN)",
    "roadStatus": "SUHO",
    "roadMaterial": "ASFALT",
    "coordinatesX": 157775,
    "coordinatesY": 549723,
    "weatherStatus": "OBLAČNO",
    "weatherTemp": 8,
    "weatherRain": 0,
    "weatherVisibility": 9,
    "weatherSnow": 0,
    "weatherWindSpeed": 30,
    "participants": [
        {
            "age": 57,
            "licenseAge": 2,
            "seatBeltUse": false,
            "resultAlcotest": 0,
            "harm": "BREZ POŠKODBE",
            "gender": "MOŠKI",
            "personType": "VOZNIK AVTOBUSA",
            "personRole": "UDELEŽENEC"
        }
    ]
}
```

__Accident:__

- `id` (int) - returned from the API, does not have to be sent
- `dateTime` (str)
  - date and time of the accident
  - example: `2022-01-03 05:30` is sent, API returns `2022-01-04T08:00:00.000Z`
- `classification` (str)
  - of all the harm people, what was the worst
  - possible types: ["S SMRTNIM IZIDOM", "Z LAŽJO TELESNO POŠKODBO", "Z MATERIALNO ŠKODO", "S HUDO TELESNO POŠKODBO"]
- `roadType` (str)
  - possible types: ["REGIONALNA CESTA", "TURISTIČNA CESTA", "REGIONALNA CESTA II. REDA", "REGIONALNA CESTA III. REDA", "GLAVNA CESTA II. REDA", "LOKALNA CESTA", "GLAVNA CESTA", "HITRA CESTA", "NASELJE BREZ ULIČNEGA SISTEMA", "AVTOCESTA", "NASELJE Z ULIČNIM SISTEMOM"]
- `sectionId` (str)
- `accidentType` (str)
  - possible types: ["OPLAŽENJE", "OSTALO", "BOČNO TRČENJE", "PREVRNITEV VOZILA", "NALETNO TRČENJE", "ČELNO TRČENJE", "POVOŽENJE ŽIVALI", "POVOŽENJE PEŠCA", "TRČENJE V OBJEKT", "TRČENJE V STOJEČE / PARKIRANO VOZILO"]
- `placeDescription` (str)
  - possible types: ["AVTOBUSNA POSTAJA", "KROŽNO KRIŽIŠČE", "CESTA", "ŽELEZNIŠKI PREHOD", "NARAVOVARSTVENO OBMOČJE", "ŽELEZNIŠKO POSTAJALIŠČE", "KOLESAR. ST. ALI PLOČNIK", "PARKIRNI PROSTOR", "PREDOR", "KRIŽIŠČE", "PREHOD ZA PEŠCE"]
- `cause` (str)
  - possible types: ["NEPRILAGOJENA HITROST", "NEPRAVILNOSTI PEŠCA", "NEPRAVILNOSTI NA CESTI", "NEPRAVILNA STRAN / SMER VOŽNJE", "NEUSTREZNA VARNOSTNA RAZDALJA", "NEPRAVILNO PREHITEVANJE", "NEPRAVILNOSTI NA VOZILU", "NEUPOŠTEVANJE PRAVIL O PREDNOSTI", "NEPRAVILNOSTI NA TOVORU", "OSTALO", "PREMIKI Z VOZILOM"]
- `trafficStatus` (str | null)
  - possible types: ["REDEK", "TEKOČ (NORMALEN)", "GOST", "NORMALEN", "KOLONA VOZIL", "ZASTOJI"]
- `roadStatus` (str)
  - possible types: ["POLEDENELO - POSIPANO", "OSTALO", "SUHO", "BLATNO", "SNEŽENO - NEPLUŽENO", "POŠKODOVANO", "MOKRO", "UDARNE JAME", "SNEŽENO - PLUŽENO", "POLEDENELO - NEPOSIPANO", "SPOLZKO", "KOLESNICE"]
- `roadMaterial` (str)
  - possible types: ["HRAPAV ASFALT / BETON", "ZGLAJEN ASFALT / BETON", "ASFALT", "BETON", "TLAKOVANO VOZIŠČE", "MAKADAM", "NERAVEN ASFALT / BETON", "OSTALO"]
- `coordinatesX` (int | null)
  - `Geo Koordinate X in Y sta z letom 2013 v D96/TM koordinatnem sistemu, pred tem v Gauß-Krüger-jev koordinatnem sistemu`
- `coordinatesY` (int | null)
- `weatherStatus` (str | null)
  - possible types: ["OBLAČNO", "DEŽEVNO", "MEGLA", "JASNO", "VETER", "TOČA", "SNEG"]
- `weatherTemp` (float)
  - unit: `°C`
- `weatherRain` (float)
  - unit: `mm`
- `weatherVisibility` (float)
  - unit: `km`
- `weatherSnow` (float)
  - unit: `cm`
- `weatherWindSpeed` (float)
- `participants` (list)
  - it cannot be null, instead send an empty list `[]`

__Participant:__

- `id` (int) - returned from the API, does not have to be sent
- `accident_id` (int) - returned from the API, does not have to be sent
- `personAge` (int)
- `personGender` (str | null)
  - possible types: ["ŽENSKI", "MOŠKI"]
- `personHarm` (str)
  - possible types: ["LAŽJA TELESNA POŠKODBA", "BREZ POŠKODBE-UZ", "BREZ POŠKODBE", "SMRT", "HUDA TELESNA POŠKODBA"]
- `personType` (str)
  - possible types: ["VOZNIK KOLESA S POMOŽNIM ELEKTRIČNIM MOTORJEM", "KOLESAR", "SKRBNIK MLADOLETNIKA", "VOZNIK MOTORNEGA KOLESA", "VOZNIK LAHKEGA ŠTIRIKOLESA", "ODGOVORNA OSEBA", "VOZNIK KOLESA Z MOTORJEM", "OSTALO", "POSAMEZNIK, S.P., KI SAMOSTOJNO OPRAVLJA DEJAVNOST IN ZAPOSLUJE DRUGE", "VOZNIK ŠTIRIKOLESA", "POTNIK", "VOZNIK TOVORNEGA VOZILA", "VOZNIK TRIKOLESA", "SAMOSTOJNI PODJETNIK", "UČITELJ VOŽNJE MED USPOSABLJANJEM KANDIDATA ZA VOZNIKA MV", "VOZNIK MOPEDA DO 25 KM/H", "VOZNIK LAHKEGA MOTORNEGA VOZILA", "VOZNIK SPECIALNEGA VOZILA", "PRAVNA OSEBA", "VOZNIK AVTOBUSA", "PEŠEC", "X-KRŠITELJ - JRM", "VOZNIK DELOVNEGA STROJA", "VOZNIK TRAKTORJA", "VOZNIK KOMBINIRANEGA VOZILA", "VOZNIK MOPEDA", "VOZNIK OSEBNEGA AVTOMOBILA"]
- `personRole` (str)
  - possible types: ["UDELEŽENEC", "POVZROČITELJ"]
- `personSeatBeltUse` (bool | null)
- `personLicenseAge` (int)
  - how many years does the person have the drivers license
- `resultAlcotest` (int)
  - unit: `mg/l`
  - `0` can also mean that it was not measured

<br>

---

## Get all accidents

__GET__ `/accidents`

__Response:__

- on success, it returns status `200` with a list of accidents

_Example:_

```json
[
    {
        "id": 8,
        "dateTime": "2022-01-04T08:00:00.000Z",
        "sectionId": "226",
        "coordinatesX": 157775,
        "coordinatesY": 549723,
        "weatherTemp": 8,
        "weatherRain": 0,
        "weatherVisibility": 9,
        "weatherSnow": 0,
        "weatherWindSpeed": 30,
        "roadType": "NASELJE Z ULIČNIM SISTEMOM",
        "trafficStatus": "TEKOČ (NORMALEN)",
        "roadStatus": "SUHO",
        "roadMaterial": "ASFALT",
        "weatherStatus": "OBLAČNO",
        "accidentType": "OSTALO",
        "placeDescription": "AVTOBUSNA POSTAJA",
        "cause": "OSTALO",
        "classification": "Z LAŽJO TELESNO POŠKODBO",
        "participants": [
            {
                "id": 11,
                "accident_id": 8,
                "age": 57,
                "licenseAge": 2,
                "seatBeltUse": false,
                "resultAlcotest": 0,
                "harm": "BREZ POŠKODBE",
                "gender": "MOŠKI",
                "personType": "VOZNIK AVTOBUSA",
                "personRole": "UDELEŽENEC"
            },
            {
                "id": 12,
                "accident_id": 8,
                "age": 84,
                "licenseAge": 0,
                "seatBeltUse": false,
                "resultAlcotest": 0,
                "harm": "LAŽJA TELESNA POŠKODBA",
                "gender": "ŽENSKI",
                "personType": "POTNIK",
                "personRole": "UDELEŽENEC"
            }
        ]
    }
]
```

<br>

---

## Get all accidents for a specific year

__GET__ `/accidents/date/{year}`

__Response:__

- on success, it returns status `200` with the list of accidents

_Example:_

```json
[
    {
        "id": 8,
        "dateTime": "2022-01-04T08:00:00.000Z",
        "sectionId": "226",
        "coordinatesX": 157775,
        "coordinatesY": 549723,
        "weatherTemp": 8,
        "weatherRain": 0,
        "weatherVisibility": 9,
        "weatherSnow": 0,
        "weatherWindSpeed": 30,
        "roadType": "NASELJE Z ULIČNIM SISTEMOM",
        "trafficStatus": "TEKOČ (NORMALEN)",
        "roadStatus": "SUHO",
        "roadMaterial": "ASFALT",
        "weatherStatus": "OBLAČNO",
        "accidentType": "OSTALO",
        "placeDescription": "AVTOBUSNA POSTAJA",
        "cause": "OSTALO",
        "classification": "Z LAŽJO TELESNO POŠKODBO",
        "participants": [
            {
                "id": 11,
                "accident_id": 8,
                "age": 57,
                "licenseAge": 2,
                "seatBeltUse": false,
                "resultAlcotest": 0,
                "harm": "BREZ POŠKODBE",
                "gender": "MOŠKI",
                "personType": "VOZNIK AVTOBUSA",
                "personRole": "UDELEŽENEC"
            }
        ]
    }
]
```

<br>

---

## Get accident

__GET__ `/accidents/{id}`

__Response:__

- on success, it returns status `200` with the accident data

_Example:_

```json
{
    "id": 8,
    "dateTime": "2022-01-04T08:00:00.000Z",
    "sectionId": "226",
    "coordinatesX": 157775,
    "coordinatesY": 549723,
    "weatherTemp": 8,
    "weatherRain": 0,
    "weatherVisibility": 9,
    "weatherSnow": 0,
    "weatherWindSpeed": 30,
    "roadType": "NASELJE Z ULIČNIM SISTEMOM",
    "trafficStatus": "TEKOČ (NORMALEN)",
    "roadStatus": "SUHO",
    "roadMaterial": "ASFALT",
    "weatherStatus": "OBLAČNO",
    "accidentType": "OSTALO",
    "placeDescription": "AVTOBUSNA POSTAJA",
    "cause": "OSTALO",
    "classification": "Z LAŽJO TELESNO POŠKODBO",
    "participants": [
        {
            "id": 11,
            "accident_id": 8,
            "age": 57,
            "licenseAge": 2,
            "seatBeltUse": false,
            "resultAlcotest": 0,
            "harm": "BREZ POŠKODBE",
            "gender": "MOŠKI",
            "personType": "VOZNIK AVTOBUSA",
            "personRole": "UDELEŽENEC"
        }
    ]
}
```

- if ID does not exist, it returns status `404` with body:

```json
{ "message": "ID not found" }
```

<br>

---

## Add new accident

__POST__ `/accidents`

__Request example:__

```json
{
    "dateTime": "2022-01-04 08:00",
    "sectionId": "226",
    "coordinatesX": 157775,
    "coordinatesY": 549723,
    "weatherTemp": 8,
    "weatherRain": 0,
    "weatherVisibility": 9,
    "weatherSnow": 0,
    "weatherWindSpeed": 30,
    "roadType": "NASELJE Z ULIČNIM SISTEMOM",
    "trafficStatus": "TEKOČ (NORMALEN)",
    "roadStatus": "SUHO",
    "roadMaterial": "ASFALT",
    "weatherStatus": "OBLAČNO",
    "accidentType": "OSTALO",
    "placeDescription": "AVTOBUSNA POSTAJA",
    "cause": "OSTALO",
    "classification": "Z LAŽJO TELESNO POŠKODBO",
    "participants": []
}
```

or

```json
{
    "dateTime": "2022-01-04 08:00",
    "sectionId": "226",
    "coordinatesX": 157775,
    "coordinatesY": 549723,
    "weatherTemp": 8,
    "weatherRain": 0,
    "weatherVisibility": 9,
    "weatherSnow": 0,
    "weatherWindSpeed": 30,
    "roadType": "NASELJE Z ULIČNIM SISTEMOM",
    "trafficStatus": "TEKOČ (NORMALEN)",
    "roadStatus": "SUHO",
    "roadMaterial": "ASFALT",
    "weatherStatus": "OBLAČNO",
    "accidentType": "OSTALO",
    "placeDescription": "AVTOBUSNA POSTAJA",
    "cause": "OSTALO",
    "classification": "Z LAŽJO TELESNO POŠKODBO",
    "participants": [
        {
            "age": 57,
            "licenseAge": 2,
            "seatBeltUse": false,
            "resultAlcotest": 0,
            "harm": "BREZ POŠKODBE",
            "gender": "MOŠKI",
            "personType": "VOZNIK AVTOBUSA",
            "personRole": "UDELEŽENEC"
        }
    ]
}
```

<br>

__Response:__

- on success, it returns status `201` and ID of the accident (which can then be used for further actions with the new accident)

_Example:_

```json
{ "id": 22313 }
```

<br>

---

## Delete accident

__DELETE__ `/accidents/{id}`

> NOTE: participants are stored separately and are deleted with the accident

<br>

__Response:__

- on success it returns status `204` with empty body

- if ID does not exist, it returns status `404` with body:

```json
{ "message": "ID not found" }
```

<br>

---

## Update accident

__PATCH__ `/accidents/{id}`

> NOTE: participants part will not be updated

<br>

__Request example:__

```json
{
    "dateTime": "2022-01-04T08:00:00.000Z",
    "sectionId": "227",
    "coordinatesX": 157775,
    "coordinatesY": 549723,
    "weatherTemp": 8,
    "weatherRain": 0,
    "weatherVisibility": 9,
    "weatherSnow": 0,
    "weatherWindSpeed": 30,
    "roadType": "NASELJE Z ULIČNIM SISTEMOM",
    "trafficStatus": "TEKOČ (NORMALEN)",
    "roadStatus": "SUHO",
    "roadMaterial": "ASFALT",
    "weatherStatus": "OBLAČNO",
    "accidentType": "OSTALO",
    "placeDescription": "AVTOBUSNA POSTAJA",
    "cause": "OSTALO",
    "classification": "Z LAŽJO TELESNO POŠKODBO",
    "participants": []
}
```

<br>

__Response:__

- on success it returns status `200` with the request data returned back

- if ID does not exist, it returns status `204` with body:

```json
{ "message": "ID not found" }
```

<br>

---

# Occupancy

## Structure

Occupancy specifies road section ID and how many cars have driven there each year.

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979.5,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": 10095,
    "sectionId": 1
}
```

`sectionID` is the only mandatory value, that has to be set and a valid number.

Data is stored for years 2021 through 2011. All years are optional. They can either be integer, decimal or `null`.

<br>

---

## Get all occupancies

__GET__ `/occupancy`

__Response:__

- on success, it returns status `200` and a list of occupancies

_Example:_

```json
[
    {
        "2011": null,
        "2012": 8155,
        "2013": 8574,
        "2014": 8460,
        "2015": 9355,
        "2016": 9946,
        "2017": 10979,
        "2018": 11566,
        "2019": 11952,
        "2020": 7441,
        "2021": 10095,
        "sectionId": 1
    }
]
```

<br>

---

## Get occupancy

__GET__ `/occupancy/{id}`

__Response:__

- on success, it returns status `200` and the occupancy

_Example:_

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": 10095,
    "sectionId": 1
}
```

- if ID does not exist, it returns status `404` with:

```json
{ "message": "ID not found" }
```

<br>

---

## Add new occupancy

__POST__ `/occupancy`

__Request example:__

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": 10095,
    "sectionId": 9999
}
```

<br>

__Response:__

- on success, it returns status `201` with received occupancy

_Example:_

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": 10095,
    "sectionId": 9999
}
```

- if ID already exists, it returns status `400` with body:

```json
{ "message": "ID already exists" }
```

<br>

---

## Update occupancy

__PATCH__ `/occupancy/{id}`

__Request example:__

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": null,
    "sectionId": 9999
}
```

<br>

__Response:__

- on success, it returns status `200` with received occupancy

_Example:_

```json
{
    "2011": null,
    "2012": 8155,
    "2013": 8574,
    "2014": 8460,
    "2015": 9355,
    "2016": 9946,
    "2017": 10979,
    "2018": 11566,
    "2019": 11952,
    "2020": 7441,
    "2021": null,
    "sectionId": 9999
}
```

- if ID does not exist, it returns status `404` with body:

```json
{ "message": "ID not found" }
```

<br>

---

## Delete occupancy

__DELETE__ `/occupancy/{id}`

__Response:__

- on success, it returns status `204` with empty body

- if ID does not exist, it returns status `404` with body:

```json
{ "message": "ID not found" }
```

# Statistics
Our API also provides endpoints for some statistics. It is all based on the data that we have in our database. The data is then consumed by our frontend application, which represents it in the form of graphs.

## Temperature (/weather-stats/temperature)

The first statiscic that we provide is the temperature at which the accidents occured by intervals. 

__Response:__

```json
{
"(-25, -20]":6,
"(-20, -15]":23,
"(-15, -10]":280,
"(-10, -5]":104,
"(-5, 0]":1957,
"(0, 5]":2879,
"(5, 10]":3794,
"(10, 15]":3662,
"(15, 20]":4228,
"(20, 25]":3194,
"(25, 30]":1755,
"(30, 35]":386,
"(35, 40]":5
}
```
Each interval contains five temperature states, for example the interval (0, 5] means from 0 (exclusive) to 5 (inclusive) degrees.

## Weather Status (weather-stats/status)

This statistic represents the amount of accidents that occured on a specific weather status.

__Response:__

```json
{
"OBLAČNO":6984,
"DEŽEVNO":1835,
"MEGLA":146,"JASNO":12562,
"VETER":11,
"TOČA":2,
"SNEG":384
}
```
## Traffic Status

## Accident Type

## Cause

## Classification

## Road Type

## Roas Material

## Road status

## Place description

## Harm

## Alcohol intoxication

## Gender

## Accidents Per Year

## Speed of the delivery

As we have over 22.000 accidents in our database, it would be impossible to make the retrival of some of the stats fast, for example accidents per year. If we wanted to do the retrival on the spot, we would have to look at every accident and perform a calculation to determine when the accident occured. To solve this issue, we have created new tables in our database as well as scripts, which fill the tables up. Those scripts are saved if we ever need them again. For example, we have an accidentsPerYear table, which contains the data for each year. The __/common-stats/accidents-per-year__ route then only has to look at that table, which makes the retrival almost instant. We can therefore achieve an almost instant display of all the statisctics on our __statistics__ page.

# Real-time accidents

Our API also supports the insertion of accidents in real time via web sockets. A user can select a location on the map and add a new accident, which is then visible to everyone without having to refresh the page. We have two web sockets that do the work:

## Listen

This socket allows the client to listen for new accidents. As soon as a client goes on the real time accidents page, they connect to this socket and subscribe to receive any updates (new accidents, posted by other users)

## Post New

This socket allows the user to post a new accident, which gets stored to the database as well as is emmited to all clients, listening on the __listen__ socket.

When the user goes on the real-time accidents page, they get all the accidents that have happened in the previous 24 hours. They also see any new accidents, should they be posted by any other user.