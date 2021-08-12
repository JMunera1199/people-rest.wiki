# People Rest Api Setup

1. Clone or download people-rest to your local machine.
2. Run npm install
3. Run npm start to start the application

# JSON Format
1. The JSON schema enforces the following JSON format.
```json
[
    {
        "firstName": "John",
        "lastName": "Doe",
        "dateOfBirth": "1990-01-01",
        "emailAddress": "JohnDoe@gmail.com",
        "socialSecurityNumber": "111-111-1111"
    }
]
```

# Testing with Postman
1. Initially the persons.json file which holds all the data is an empty array.  A POST should be done first to populate the person.json file.  This is where all the People are stored and can be UPDATED and DELETED.  In Postman click on the Body tab and make sure it is set to Raw and the dropdown is set to JSON.  This will send in the application/json header allowing it to pass validation.

POST: /person
http://localhost:8080/people/person
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/post.PNG)

2. GET: /person
http://localhost:8080/people/person
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/get_request_1.PNG)

3. GET: /person/:socialSecurityNumber
http://localhost:8080/people/person/111-111-2222
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/get_request_2.PNG)

4. PUT: /person/:socialSecurityNumber
http://localhost:8080/people/person/111-111-2222
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/put.PNG)

5. DELETE: /person/:socialSecurityNumber
http://localhost:8080/people/person/111-111-1111
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/delete.PNG)

# Testing with Curl
1. POST

```bash
$ curl -d '[{"firstName": "John", "lastName": "Doe", "dateOfBirth": "1990-01-01", "emailAddress": "JohnDoe@gmail.com", "socialSecurityNumber": "111-111-1111"}]' -H 'Content-Type: application/json' http://localhost:8080/people/person
```

2. GET

```bash
$ curl http://localhost:8080/people/person
```

3. GET with parameter

```bash
$curl http://localhost:8080/people/person/111-111-1111
```

4. PUT

```bash
$ curl -X PUT -d '[{"firstName": "Jane", "lastName": "Doe", "dateOfBirth": "2021-01-01", "emailAddress": "JaneDoe@gmail.com", "socialSecurityNumber": "111-111-1111"}]' -H 'Content-Type: application/json' http://localhost:8080/people/person/111-11-1111
```
