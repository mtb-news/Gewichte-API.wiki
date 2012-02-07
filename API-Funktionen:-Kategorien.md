# API Funktionen: Kategorien

* Kategoriebaum abrufen
* Kategorieliste abrufen

## Kategoriebaum abrufen

Mit dieser Funktion wird der gesamte Kategoriebaum erzeugt.

### URL

`/api/v1/categories/tree.json`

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
                "id": "1", 
                "title": "Rahmen",
                "can_contain_products": false, 
                "counter_products": 0,
                "counter_images": 0
                "subcategories" : [
                    {
                        "id": "2", 
                        "title": "Full-Suspension",
                        "can_contain_products": true, 
                        "counter_products": 12, 
                        "counter_images": 15,
                        "subcategories" : []
                    },
                    ...
                ]
            },
            ...
        ]
    }
}
```
