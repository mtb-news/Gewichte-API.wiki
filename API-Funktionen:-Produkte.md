# API Funktionen: Produkte

* Produktdetails abrufen
* Neues Produkt hochladen
* Bild zu vorhandenem Produkt hochladen

## Produktdetails abrufen

### URL

`/api/v1/products/get/<ID>.json`

* `ID`: Produkt-ID, z. B. `2437`

### GET-Parameter

n/a

### Beispielausgabe

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "product" : {
            "id" : 2437,
            "category" : {
                "id" : "13",
                "title": "Kettenblatt",
            },
            "manufacturer" : {
                "id" : "388",
                "name" : "Specialites TA",
            },
            "user" : {
                "id" : 257,
                "name" : "rik",
            },
            "name" : "C116",
            "size" : "44Z, 146 mm",
            "year" : "2007",
            "weight_claimed" : 63.0,
            "weight_average" : 59.6,
            "comment" : "Weitere Informationen zum Produkt (optional)",
            "link" : "http://www.specialites-ta.com/plateau-c116.html",
            "images" : [
                {
                    "id" : 2600,
                    "user" : {
                        "id" : 257,
                        "name" : "rik",
                    },
                    "weight" : 59.6,
                    "urls" : {
                        "micro" : {
                            "url" : "http://gewichte.mtb-news.de/img/yyy/micro_image.jpg",
                            "width" : 50,
                            "height" : 50
                        }
                        "thumb" : {
                            "url" : "http://gewichte.mtb-news.de/img/yyy/thumb_image.jpg",
                            "width" : ...
                        },
                        ...
                    }
                },
                ...
            ]
        }
    }
}
```
## Neues Produkt hochladen

### URL

`/api/v1/products/add.json`

### POST-Daten

```javascript
{
    "category": "13",
    "manufacturer": "388",
    "name": "C116",
    "size": "44Z, 146 mm",
    "year" : "2007",
    "weight_claimed" : 63.0,
    "weight_real" : 59.6,
    "comment" : "Weitere Informationen zum Produkt (optional)",
    "link" : "http://www.specialites-ta.com/plateau-c116.html",
    "photo" : "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAEBAQEBAQEBAQ (...) c+/55WWvft0k+6fbp3Z//9k="
}
```

Gültige Werte:

* ***category***: eine gültige Kategorie-ID (Pflicht), muss im [Kategoriebaum](https://github.com/mtb-news/Gewichte-API/wiki/API-Funktionen:-Kategorien) enthalten sein und dort bei `can_contain_products` den Wert `true` enthalten
* ***manufacturer***: eine gültige Hersteller-ID (Pflicht)
* ***name***: Name des Produkts (ohne Herstellername, Pflicht)
* ***size***: Die Größe, zum Beispiel 27,2 mm (Sattelstützen), XL (Rahmen), 11-32 (Ritzelpaket) usw. (optional)
* ***year***: das Modelljahr, z. B. 2012 oder 2007 (Pflicht)
* ***weight_claimed***: Herstellerangabe des Gewichts in Gramm, z. B. 235.5 (nur Zahl, optional)
* ***weight_real***: Das gemessene Gewicht in Gramm, z. B. 230.8 (nur Zahl, Pflicht)
* ***comment***: Freitext-Beschreibungsfeld (optional)
* ***link***: Homepage des Produkts (optional)
* ***photo***: Bilddaten, JPG, [Base64](http://en.wikipedia.org/wiki/Base64)-codiert (Pflicht)

### Beispielausgabe

Im Response wird die ID des erzeugten Eintrags geliefert.

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "product": {
            "id": 2462383
        }
    }
}
```

Wenn die Daten des Eintrags ungültig sind, steht im Feld ***status*** der Wert `ERROR`, in ***messages*** findet sich ein Array-Eintrag `ERR_INVALID_FIELDS` und in ***data*** eine detaillierte Liste der fehlerhaften Felder. Beispiel:

```javascript
{
    "status": "ERROR",
    "messages": ["ERR_INVALID_FIELDS"],
    "data": {
        "category": "Bitte eine gueltige Kategorie angeben",
        "weight_claimed": "Bitte Fliesskommazahl angeben",
    }
}
```

## Bild zu vorhandenem Produkt hochladen

### URL

`/api/v1/images/add.json`

### POST-Daten

```javascript
{
    "product": "137",
    "weight_real" : 59.6,
    "photo" : "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAEBAQEBAQEBAQ (...) c+/55WWvft0k+6fbp3Z//9k="
}
```

Gültige Werte:

* ***product***: eine gültige Kategorie-ID (Pflicht)
* ***weight_real***: Das gemessene Gewicht in Gramm, z. B. 230.8 (nur Zahl, Pflicht)
* ***photo***: Bilddaten, JPG, [Base64](http://en.wikipedia.org/wiki/Base64)-codiert (Pflicht)

### Beispielausgabe

Im Response wird die Produkt-ID des erzeugten Eintrags geliefert.

```javascript
{
    "status": "OK",
    "messages": [],
    "data": {
        "product": {
            "id": 2462383
        }
    }
}
```

Wenn die Daten des Eintrags ungültig sind, steht im Feld ***status*** der Wert `ERROR`, in ***messages*** findet sich ein Array-Eintrag `ERR_INVALID_FIELDS` und in ***data*** eine detaillierte Liste der fehlerhaften Felder. Beispiel:

```javascript
{
    "status": "ERROR",
    "messages": ["ERR_INVALID_FIELDS"],
    "data": {
        "weight_claimed": "Bitte Fliesskommazahl angeben",
    }
}
```