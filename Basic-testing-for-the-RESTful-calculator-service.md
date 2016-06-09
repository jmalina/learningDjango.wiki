An initial curl request which acts as a get against the api and should return a json blob of what's in the database

`curl http://localhost:8000/calculations/`

A curl that will send a POST to our api and insert a new calculation

`curl --user iamtwo:passwordiamtwo  -X POST http://localhost:8000/calculations/ -d "name=sixth&calculation=1*4"`

