To update a document perform a PUT operation with the corresponding MongoDB id and the desired modification ad a JSON BODY.
```html
PUT
/people/5a4bd922f2fbd7270d68750d
```
```javascript
{
   "name": "Prince Noctis",
}
```

It's possible to delete more than one document passing query parameters in the URL.
```html
PUT
/people?name=Noctis
```
```javascript
{
   "name": "Prince Noctis",
}
```

The result will inform on how many items has matched and how many modified.
