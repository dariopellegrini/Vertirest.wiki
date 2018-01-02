Welcome to the Vertirest wiki!

Vertirest lets you to create a complete backend with REST operations, login, sign up, Facebook login and permissions with few lines of code.

## Initialization
In order to configure the backend a Vertirest object must be instantiated:
```kotlin
val vertirest = Vertirest(vertx, "mongodb://user:password@localhost:23333")
```
The first parameter is a Vertx instance, cause this library is based on Vert.x.
The second parameter is the address of a MongoDB database.

## Adding routes
What we want now is to have configured all of the main REST operations: GET (read), POST (create), DELETE (delete), PUT (update).
In order to do so, first of all we must create a model class
```kotlin
class SamplePerson(
    var _id: String = "",
    var name: String? = null,
    var surname: String? = null,
    var age: Int = 0,
    var gender: String? = null
    var hobbies: List<String>? = null)
```
Then we add the route we want to vertirest
```kotlin
vertirest.configureRoutes("people", SamplePerson::class.java)
```

## Starting the server
Finally the server can be started with a custom or environment port
```kotlin
val port = System.getenv("PORT") ?: "5050"
vertirest.startHttpServer(port.toInt(), "0.0.0.0")
```