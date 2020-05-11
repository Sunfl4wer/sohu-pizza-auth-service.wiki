# API
`/pizza/auth/signin`
* Method: POST
* Required JSON body example
````javascript
{
	"username":"0389875270",
	"password":"Sunfddad"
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
1. Wrong username or password
* Return HTTP 401 (UNAUTHORIZED)
* Set the Content-Type, request in the header
* Data with error response body
### Example
````javascript
{
    "timestamp": "2020-05-11T06:27:09.719+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "Error: Wrong Username or Password!",
    "path": "/pizza/auth/signin"
}
````