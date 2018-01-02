# Routes
To create a route first of all a model class is necessary
```kotlin
class SamplePerson(
    var _id: String = "",
    var name: String? = null,
    var surname: String? = null)
```
Than add configure the route using a Vertirest instance
```kotlin
vertirest.configureRoutes("people", SamplePerson::class.java)
```

## REST operations
- [GET](https://github.com/dariopellegrini/Vertirest/wiki/GET)
- [POST](https://github.com/dariopellegrini/Vertirest/wiki/POST)
- [DELETE](https://github.com/dariopellegrini/Vertirest/wiki/DELETE)
- [UPDATE](https://github.com/dariopellegrini/Vertirest/wiki/UPDATE)