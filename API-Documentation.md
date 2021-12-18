# Models
## Scenario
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
