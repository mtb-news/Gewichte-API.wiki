# API Funktionen: Benutzer

* Eigenes Benutzerprofil abfragen

## Eigenes Benutzerprofil abfragen

### URL

`/api/v1/user/me.json`

### GET-Parameter

n/a

### Beispielausgabe

```json
{
  "status": "OK",
  "messages": [],
  "data": {
    "user": {
      "id": "257",
      "name": "m",
      "url": "https://gewichte.mtb-news.de/user/257",
      "forum_profile_url": "https://www.mtb-news.de/forum/m/profile.257/"
    }
  }
}
```
