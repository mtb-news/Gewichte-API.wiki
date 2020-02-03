# API Funktionen: Suche

* Keyword-Suche

## Keyword-Suche

### URL

`/api/v1/search/keyword.json`


### GET-Parameter

* `q`: Suchbgriff, z. B. `skyline`

### Beispielausgabe

```json
{
  "status": "OK",
  "messages": [],
  "data": {
    "products": [
      {
        "product": {
          "id": "3512",
          "url": "https://gewichte.mtb-news.de/product-3512/tune-sattelklemme-wurger-skyline",
          "category": {
            "id": "37",
            "title": "Sattelklemme"
          },
          "manufacturer": {
            "id": "345",
            "name": "Tune"
          },
          "user": {
            "id": "179511",
            "name": "mi2"
          },
          "name": "Würger Skyline",
          "size": "38.0mm",
          "year": null,
          "weight_claimed": "5.00",
          "weight_average": "5.10",
          "comment": "",
          "link": "",
          "images": [
            {
              "id": "4473",
              "user": {
                "id": "179511",
                "name": "mi2"
              },
              "weight": "5.10",
              "urls": {
                "micro": {
                  "url": "https://gewichte.mtb-news.de/img/58/9d/be/589dbed54ee9a804e4b38b3c9f70573537699dce/micro_CIMG3252.JPG",
                  "width": 96,
                  "height": 100
                },
                "thumb": {
                  "url": "https://gewichte.mtb-news.de/img/58/9d/be/589dbed54ee9a804e4b38b3c9f70573537699dce/thumb_CIMG3252.JPG",
                  "width": 192,
                  "height": 200
                },
                "medium": {
                  "url": "https://gewichte.mtb-news.de/img/58/9d/be/589dbed54ee9a804e4b38b3c9f70573537699dce/medium_CIMG3252.JPG",
                  "width": 480,
                  "height": 500
                },
                "large": {
                  "url": "https://gewichte.mtb-news.de/img/58/9d/be/589dbed54ee9a804e4b38b3c9f70573537699dce/large_CIMG3252.JPG",
                  "width": 893,
                  "height": 930
                }
              }
            }
          ]
        }
      }
    ]
  }
}
```
