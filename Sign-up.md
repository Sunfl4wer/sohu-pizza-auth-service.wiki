# API
`/pizza/auth/signup`
* Method: POST
* Required JSON body example
````javascript
{
    "firstName": "no",
    "lastName": "name",
    "username": "44989",
    "email": "r@gmail.com",
    "password": "jdddhffhjhjh",
    "address": "7 street HCM VietNam",
    "birthDate": "24-07-2020",
    "roles":["ROLE_USER"]
}
````
# Contract
## Success Response
* Return HTTP 201 (CREATED)
* Set the Content-Type, request in the header
* Data with JSON body containing user information
* Links with "self" and "sign up" relation
### Example
````javascript
{
    "code": 200,
    "data": {
        "id": "5eb53755c9cb6804f57f9045",
        "firstName": "Son",
        "lastName": "Nguyen Thai",
        "username": "0389875270",
        "email": "sunfl4wer@gmail.com",
        "address": "68/54 Đồng Nai, phường 13, quận 10, TP HCM",
        "birthDate": "1997-07-24",
        "roles": [],
        "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIwMzg5ODc1MjcwIiwiaWF0IjoxNTg5MTc4MzUyLCJleHAiOjE1ODkxODY5OTJ9.8VWgWmT9u6XoKjhosmchzMllb5JhUbE1C9-Hzmh1aryO98PukqZQceqrXC6JFeHNfBc_sCDeaRnwj-zq8Bwy_Q",
        "tokenType": "Bearer"
    },
    "links": [
        {
            "href": "http://sohu-pizza-auth-service.herokuapp.com/pizza/auth/signin",
            "relation": "Self",
            "method": "POST"
        },
        {
            "href": "http://sohu-pizza-auth-service.herokuapp.com/pizza/auth/signup",
            "relation": "Sign Up",
            "method": "POST"
        }
    ]
}
````
## Exception Response
1. Username existed
* Return HTTP 400 (UNAUTHORIZED)
* Set the Content-Type, request in the header
* Data with error response body
### Example
````javascript
{
    "errors": {
        "timestamp": "2020-05-11T13:34:39.545",
        "status": "BAD_REQUEST",
        "code": 400,
        "message": "Request body is invalid.",
        "reason": "Bad input params.",
        "where": {
            "username": "0389875270"
        },
        "when": {
            "username": "Already existed!"
        }
    }
}
````
2. Email existed
* Return HTTP 400 (UNAUTHORIZED)
* Set the Content-Type, request in the header
* Data with error response body
### Example
````javascript
{
    "errors": {
        "timestamp": "2020-05-11T13:36:04.995",
        "status": "BAD_REQUEST",
        "code": 400,
        "message": "Request body is invalid.",
        "reason": "Bad input params.",
        "where": {
            "email": "sunfl4wer@gmail.com"
        },
        "when": {
            "email": "Already existed!"
        }
    }
}
````