To delete a document perform a DELETE operation with the corresponding MongoDB id.
```html
DELETE
/people/5a4bd922f2fbd7270d68750d
```

It's possible to delete more than one document passing a JSON object with the selected parameters as body.
```html
DELETE
/people
```
```javascript
{
    "name": "Noctis",
}
```

The result will inform on how many items has been deleted.
