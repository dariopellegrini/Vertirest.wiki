A model can have one or more attributes which represent geographic coordinates.
In order to achieve this use GeoLocation object.
```kotlin
class SamplePointOfInterest(
    var _id: String = "",
    var name: String? = null,
    var location: GeoLocation? = null,
```


For creation (POST) HTTP body must contain a JSON with the type of geometry and coordinates.
```javascript
{
  "name": "Italian city",
  "location": {
    "type": "Point",
    "coordinates": [45.539264, 10.222307]
  }
}
```

Query of these attributes can be done using $query parameter in a [GET](https://github.com/dariopellegrini/Vertirest/wiki/GET) request, using MongoDB geospatial query operators.
```http
GET
http://localhost:5050/poi?$query={"location":{"$near":{"$geometry":{"type":"Point","coordinates":[45.6362087,10.1022332]}, "$maxDistance": 500}}}}
```

For more information check [MongoDB documentation](https://docs.mongodb.com/manual/reference/operator/query-geospatial/).