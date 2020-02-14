# API Funktionen: Produkte

* Produktdetails abrufen
* Produkte abrufen
* Neues Produkt hochladen
* Bild zu vorhandenem Produkt hochladen

## Produktdetails abrufen

### URL

`/api/v1/products/get/<ID>.json`

* `ID`: Produkt-ID, z. B. `2437`

### GET-Parameter

n/a

### Beispielausgabe

```json
{
    "status": "OK",
    "messages": [],
    "data": {
        "product" : {
            "id" : 2437,
            "url" : "http://gewichte.mtb-news.de/product-969/specialites-ta-kettenblatt-c116",
            "category" : {
                "id" : "13",
                "title" : "Kettenblatt",
                "url" : "http://gewichte.mtb-news.de/category-13/kettenblatt"
            },
            "manufacturer" : {
                "id" : "388",
                "name" : "Specialites TA",
                "url" : "http://gewichte.mtb-news.de/manufacturer-388/specialites-ta"
            },
            "user" : {
                "id" : 257,
                "name" : "rik",
                "url" : "http://gewichte.mtb-news.de/user/257"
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
## Produkte abrufen

Produkte können als Liste abgerufen werden. Es gibt verschiedene Produktlisten:

* Produkte einer Kategorie
* Produkte eines Herstellers
* Produkte die ein Benutzer angelegt hat
* alle Produkte

### URLs

* `/api/v1/products/category/<ID>.json`
* `/api/v1/products/manufacturer/<ID>.json`
* `/api/v1/products/user/<ID>.json`
* ***TODO:*** `/api/v1/products/all.json`

Hierbei muss `<ID>` durch die jeweilige ID ersetzt werden.

### GET-Parameter

* `limit` - Anzahl der Einträge begrenzen (Default: 20 Einträge, Maximum: 100 Einträge)
* `from` - Offset für Paginierung (wie viele Einträge bei der Ausgabe überspringen; Default: 0)
* `sort` - Feld welches sortiert werden soll (mögliche Werte: `name`, `date`; Default: `name`)
* `direction` - Sortierrichtung

### Beispielausgabe

Das `data`-Segment des Response enthält für die Listen "Hersteller", "Kategorie" und "Benutzer" zwei Einträge: zum einen die Produktliste, zum anderen den Datensatz, welcher die jeweilige Liste definiert (also die Kategorie-, Hersteller- oder Benutzerdaten). Das folgende Beispiel enthält die Kategoriedaten. Für die Liste aller Produkte enthält das `data`-Segment als einzigen Eintrag nur die Produktliste.

```json
{
    "status": "OK"
    "messages": [],
    "data": {
        "category": {
            "id": "75",
            "title": "Flasche"
        },
        "products": [
            {
                "product": {
                    "category": {
                        "id": "75",
                        "title": "Flasche"
                    },
                    "comment": "Konisch geformt, mit tune Wassertraeger (=FlaHa) kompatibel.",
                    "id": "1127",
                    "url": "http://gewichte.mtb-news.de/product-1127/tune-flasche-wasserflasche",
                    "images": [
                        {
                            "id": "1313",
                            "urls": {
                                "large": {
                                    "height": 505,
                                    "url": "http://gewichte.mtb-news.de/img/c7/e1/02/c7e102d774d34558efa1850a81be51e1741b5ee8/large_tune_750ml_WaFla.JPG",
                                    "width": 600
                                },
                                "medium": {
                                    "height": 421,
                                    "url": "http://gewichte.mtb-news.de/img/c7/e1/02/c7e102d774d34558efa1850a81be51e1741b5ee8/medium_tune_750ml_WaFla.JPG",
                                    "width": 500
                                },
                                "micro": {
                                    "height": 84,
                                    "url": "http://gewichte.mtb-news.de/img/c7/e1/02/c7e102d774d34558efa1850a81be51e1741b5ee8/micro_tune_750ml_WaFla.JPG",
                                    "width": 100
                                },
                                "thumb": {
                                    "height": 168,
                                    "url": "http://gewichte.mtb-news.de/img/c7/e1/02/c7e102d774d34558efa1850a81be51e1741b5ee8/thumb_tune_750ml_WaFla.JPG",
                                    "width": 200
                                }
                            },
                            "user": {
                                "id": "195652",
                                "name": "Fujisan"
                            },
                            "weight": "90.50"
                        }
                    ],
                    "link": "http://www.tune.de/",
                    "manufacturer": {
                        "id": "345",
                        "name": "Tune"
                    },
                    "name": "Wasserflasche",
                    "size": "750ml",
                    "user": {
                        "id": "195652",
                        "name": "Fujisan"
                    },
                    "weight_average": "90.50",
                    "weight_claimed": "94.00",
                    "year": "2009"
                }
            }
        ]
    },
}
```

## Neues Produkt hochladen

### URL

`/api/v1/products/add.json`

### POST-Daten

```json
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

Im Response wird der komplette Datensatz des erzeugten Eintrags geliefert (wie bei „Produktdetails abrufen“)

```json
{
    "status": "OK",
    "messages": [],
    "data": {
        "product" : {
            "id" : 99999,
            "url" : "http://gewichte.mtb-news.de/product-99999/specialites-ta-kettenblatt-c116",
            "category" : {
                "id" : "13",
                "title" : "Kettenblatt",
                "url" : "http://gewichte.mtb-news.de/category-13/kettenblatt"
            },
            "manufacturer" : {
                "id" : "388",
                "name" : "Specialites TA",
                "url" : "http://gewichte.mtb-news.de/manufacturer-388/specialites-ta"
            },
            "user" : {
                "id" : 257,
                "name" : "rik",
                "url" : "http://gewichte.mtb-news.de/user/257"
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
}```

Wenn die Daten des Eintrags ungültig sind, steht im Feld ***status*** der Wert `ERROR`, in ***messages*** findet sich ein Array-Eintrag `ERR_INVALID_FIELDS` und in ***data*** eine detaillierte Liste der fehlerhaften Felder. Beispiel:

```json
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

```json
{
    "product": "137",
    "weight_real" : 59.6,
    "photo" : "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAEBAQEBAQEBAQ (...) c+/55WWvft0k+6fbp3Z//9k="
}
```

Gültige Werte:

* ***product***: eine gültige Produkt-ID (Pflicht)
* ***weight_real***: Das gemessene Gewicht in Gramm, z. B. 230.8 (nur Zahl, Pflicht)
* ***photo***: Bilddaten, JPG, [Base64](http://en.wikipedia.org/wiki/Base64)-codiert (Pflicht)

### Beispielausgabe

Im Response wird die Produkt-ID des erzeugten Eintrags geliefert.

```json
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

```json
{
    "status": "ERROR",
    "messages": ["ERR_INVALID_FIELDS"],
    "data": {
        "weight_claimed": "Bitte Fliesskommazahl angeben",
    }
}
```