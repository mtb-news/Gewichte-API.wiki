# API Funktionen: Kategorien

## Kategorieliste abrufen

### URL

`/api/v1/categories/list.json`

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
                "parent_id" : "0",
                "title": "Rahmen",
                "can_contain_products": false, 
                "counter_products": 0,
                "counter_images": 0
                "children" : 
                {
                    "id": "2", 
                    "parent_id" : "1",
                    "title": "Full-Suspension",
                    "can_contain_products": true, 
                    "counter_products": 12, 
                    "counter_images": 15
                },
                ...
            },
            {
                ...
            },
            ...
        ]
    }
}
```
