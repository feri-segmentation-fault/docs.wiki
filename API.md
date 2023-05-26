# Accidents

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

__Data structure:__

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