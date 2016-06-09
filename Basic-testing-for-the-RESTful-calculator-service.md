This describes how to perform our basic CRUD operations against the restcalc service.

An initial curl request which acts as a get against the api and should return a json blob of what's in the database

`curl http://localhost:8000/calculations/`

A curl that will send a POST to our api and insert a new calculation

`curl --user iamtwo:passwordiamtwo  -X POST http://localhost:8000/calculations/ -d "name=sixth&calculation=1*4"`

A curl that will send a PUT to our api and update a calculation

`curl --user iamtwo:passwordiamtwo  -X PUT http://localhost:8000/calculations/8/ -d "name=sixth&calculation=1*9"`

A curl that will send a DELETE to our api and delete a calculation

`curl --user iamtwo:passwordiamtwo  -X DELETE http://localhost:8000/calculations/7/`