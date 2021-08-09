# People Rest Api Setup

1. Clone or download people-rest to your local machine.
2. Run npm install
3. Run npm start to start the application

# Testing with Postman
1. Initially the People file which holds all the data is an empty array.  A POST should be done first to populate the person.json file.  This is where all the People are stored and can be UPDATED and DELETED.

POST /person
http://localhost:8080/people/person/111-111-2222
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/post.PNG)

1. GET /person
   http://localhost:8080/people/person
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/get_request_1.PNG)

2. GET /person/:socialSecurityNumber
http://localhost:8080/people/person/111-111-2222
![](https://github.com/JMunera1199/people-rest/blob/master/testing/images/get_request_2.PNG)

