# POST

Create a document is simple as making a POST request with a JSON body.
Having a model like this
```kotlin
class SamplePerson(
    var _id: String = "",
    var name: String? = null,
    var surname: String? = null)
```

this is the request
```html
/people
```
```javascript
{
"name":"John",
"surname":"Doe"
}
```

The response will return the created document with its _id.
```javascript
{
    "name": "Noctis",
    "surname": "Lucis Caelum",
    "_id": "5a4bd922f2fbd7270d68750d"
}
```
