# API Funktionen: Produkte

* Produkt/Messung hochladen

## Produkt/Messung hochladen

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

* ***category***: eine gültige Kategorie-ID
* ***manufacturer***: eine gültige Hersteller-ID
* ***name***: Name des Produkts (ohne Herstellername)
* ***size***: Die Größe, zum Beispiel 27,2 mm (Sattelstützen), XL (Rahmen), 11-32 (Ritzelpaket) usw. (optional)
* ***year***: das Modelljahr, z. B. 2012 oder 2007
* ***weight_claimed***: Herstellerangabe des Gewichts in Gramm, z. B. 235.5 (nur Zahl)
* ***weight_real***: Das gemessene Gewicht in Gramm, z. B. 230.8 (nur Zahl)
* ***comment***: Freitext-Beschreibungsfeld
* ***link***: Homepage des Produkts
* ***photo***: Bilddaten, Base64-codiert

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

Wenn die Daten des Eintrags ungültig sind, steht im Feld ***status*** der Wert `ERROR` und in ***messages*** eine Liste der Fehler. Beispiel:

```javascript
{
    "status": "ERROR",
    "messages": {
        "category": "Bitte eine gültige Kategorie angeben",
        "weight_claimed": "Bitte Fließkommazahl angeben",
    },
    "data": null
}
```
