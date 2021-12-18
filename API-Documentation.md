# API Reference
## Scenario
### POST /api/scenario
Read scenario and return it as response
#### Parameters
* <a href="#scenario-model">scenario</a> (required) - scenario passed in request body
#### Response
| Code | Description |
|:---:| --- |
| 200 | Returns <a href="#scenario-model">scenario</a> identical to passed in POST request |
| 405 | Method not allowed |
| 415 | Content-type header is not application/json |

#### Example
```bash
curl -v -X POST -H 'Content-type: application/json' http://localhost:8080/api/scenario -d @scenario.json
```

## Keywords
### POST /api/scenario/keywords
Count keywords in scenario
#### Parameters
* <a href="#scenario-model">scenario</a> (required) - scenario passed in request body
#### Response
| Code | Description |
|:---:| --- |
| 200 | Returns <a href="#keywords-count">keywords count</a> message with number of keywords in scenario |
| 405 | Method not allowed |
| 415 | Content-type header is not application/json |

#### Example
```bash
curl -v -X POST -H 'Content-type: application/json' http://localhost:8080/api/scenario/keywords -d @scenario.json
```




# Models
## Scenario Model
```json
{
  "title": "Dodanie książki",
  "actors": [
    "Bibliotekarz"
  ],
  "systemActors": [
    "System"
  ],
  "steps": [
    {
      "name": "Wyświetla się fomularz",
      "childrenSteps": null
    },
    {
      "name": "IF: Bibliotekarz pragnie dodać egzemplarz książki",
      "childrenSteps": [
        {
          "name": "Bibliotekarz wybiera opcję definiowania egzemplarzy",
          "childrenSteps": null
        },
        {
          "name": "System prezentuje zdefiniowane egzemplarze",
          "childrenSteps": null
        }
      ]
    }
  ]
}
```

## Keywords Count
```json
{
  "keywords": 0, (integer)
}
```




