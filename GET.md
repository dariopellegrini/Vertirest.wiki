## Read all
To read information from DB use a GET operation with the route. It will return a JSON with the list of the documents.
```http
GET
/people
```

## Query
To perform a query arguments are passed as GET parameters. It will return a JSON with the list of the documents with the matching documents.
```http
GET
/people?name=John&surname=Doe
```

Then cause all of this is working with MongoDB, it's possible to add a MongoDB query using the $query parameter name.
```http
GET
/people?$query={"age":{"$gt":21}}
```

## Other operations
MongoDB select, sort, limit, skip operation is supported using $select, $sort, $limit, $skip parameters.
```http
GET
/people?$select={"name":1}&$sort={"name":1}&$limit=2$skip=5
```
