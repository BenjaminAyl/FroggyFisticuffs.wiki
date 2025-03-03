### /board/

**/add/**
BODY: {JSON Object}
* POST method, stores a "board" object into the database
* Returns True (bool)

**/generate/{difficulty}**

* GET method, returns a "board" of the specified difficulty
* Returns Arrangement (string)

### /user/

**/register/**
BODY: {JSON Object}
* POST method, stores a new user in the users table
* Returns True if the user is registered successfully
* Returns False if the username of the information passed in belongs to a pre-existing account

**/check-user/{username}**

* GET method
* Returns True if the user already exists in the database
* Returns False if the user does not exist in the database
