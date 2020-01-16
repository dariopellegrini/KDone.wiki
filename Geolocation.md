# Geolocation

Adding `Geolocation` attribute to a model, enables Geo queries through `_query` parameter inside a `GET` request.

```kotlin
data class Poi(val name: String,
               val description: String,
               val location: GeoLocation)
```

This will add a `Geolocation` attribute to API requests.  
Body will be made like that
```json
```