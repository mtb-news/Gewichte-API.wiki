# API Funktionen: Hersteller

## Herstellerliste abrufen

### URL

`/api/v1/manufacturers/list.json`

### GET-Parameter

* keine

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [], 
    "data": {
        "categories": [
            {
                "id": "289", 
                "name" : "Shimano"
            },
            {
                "id": "290", 
                "name" : "Sidi"
            },
            {
                ...
            },
            ...
        ]
    }
}
```
