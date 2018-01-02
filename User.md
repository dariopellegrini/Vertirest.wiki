Vertirest supports signup, login and Facebook access.

## Initialization
To access user functionalities a User model must be created. It must be a subclass of VertirestUser.
VertirestUser already deals with common user attributes like id, username, password and token. That's why a VertirestUser subclass should only contains additional attribute.
```kotlin
class SampleUser(val name: String? = null): VertirestUser()
```
Then the only thing to do is to configure Vertirest instance.
```kotlin
vertirest.configureUser(SampleUser::class.java)
```

## Routes
### Signup
For registration POST route (it is 'users' by default) is available that needs a JSON with router attributes. It will return user document and a token for further requests. The token is inside response header.
```http
POST
/users
```
It will need a JSON containing users attributes (username, password, ecc...). Passwords are hashed with sha512.
```javascript
{
  "username": "noctis@lucis.com",
  "password": "mypassword",
  "name": "Noctis"
}
```
### Login
For login a POST route is available. It will return user document and a token for further requests. The token is inside response header.
```http
POST
/users/login
```
As body it needs a JSON with username and password.
```javascript
{
  "username": "noctis@lucis.com",
  "password": "mypassword"
}
```
### Logout
For logout a POST route is available.
```http
POST
/users/logout
```

## Token
Login requests, if successful, will return a token in the header, than should be used for authenticated requests.
A logout with a correct header will destroy this token.

## Validators
It's possible to implement username and password validators, overriding their implementations in the model class.
```kotlin
override val usernameValidator: Boolean?
        get() = username.isEmailValid
override val passwordValidator: Boolean?
        get() = password.length >= 8
```

## Facebook access
Facebook access is supported. It needs a configuration using a valid Facebook AppID and App Secret.
```kotlin
vertirest.configureUser(SampleUser::class.java, FacebookConfiguration(appID = "<App ID>", appSecret = "<App secret>"))
```

This will activate another route.
```http
POST
/users/facebook
```
It needs a JSON with additional user's Facebook token and user's Facebook ID.
```http
{
  "email":"noctis@lucis.com",
  "token":"<token>",
  "userID":"<ID>"
}
```
Then the response header will contain current user token.