# API Reference
## Scenario
### POST /api/scenario
Read scenario and return it as response
#### Parameters
* <a href="#scenario-model">scenario</a> (required) - scenario passed in request body
#### Response
| Code | Description |
|:---:| --- |
| 405 | Method not allowed |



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



