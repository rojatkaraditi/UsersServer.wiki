# **Project Title**

## **API Design**

The API for this project allows a user to create a new account, login to the application, view users in the system using various filters, edit their personal profile and logout of the app. The API uses MongoDB Atlas cloud database and Digital Ocean Ubuntu droplet for hosting our API.

The end points are as follows:
1. POST: 167.99.228.2:3000/api/v1/signup
2. GET: 167.99.228.2:3000/api/v1/login
3. GET: 167.99.228.2:3000/api/v1/users/<user_id>
4. GET: 167.99.228.2:3000/api/v1/users
5. PUT: 167.99.228.2:3000/api/v1/users
6. GET: 167.99.228.2:3000/api/v1/users/logout

Before any or some of this functionality is provided, this API will execute some custom middleware as discussed below:

### `Middleware`
**1. Connecting to Database:**

Before hitting any of the above listed endpoints our API needs to connect to our MongoDB Atlas database to retrieve/save/update data. This middleware will establish this connection with the database using a database URL before processing any request. If the connection is established, the request will forward to the intended endpoint, otherwise an error response will be returned the users specifying that the database connection cannot be established.

**2. Authenticating user:**

This middleware will execute only for users who are logged into the system using either login or signup functionality. Whenever a user tries to get user information, edit his/her personal profile or logout a JWT bearer token needs to be specified in the Authorization header in the request along with other endpoint specific data. This middleware will check for this token. If the token is not found in the request, has elapsed the duration of 1 hour since its issuance or is used for logout by the user then an error response will be sent to the users with an appropriate response, otherwise on successful validation of the token the API will then proceed to fulfill the request using the appropriate endpoint. The JWT is created and validated in the API using jsonwebtoken library of node. Every issued token has 60 minutes time to live after which the token will be treated as invalid. 

Let's now discuss the API end points in details:

### `API Endpoints`

**1. POST: 167.99.228.2:3000/api/v1/signup**

This endpoint is used to create and login a new user into the system. A user needs to sign up with application in order to access any functionality it offers. In order to sign in, they need to provide user first name, last name, age, gender, email id and password in the POST body of the request. The user will be created only if the first name and last name are alphabetic values, age is an integer value, email id is of the correct format, gender is either male or female and all the fields specified earlier are part of the body of the request, otherwise an appropriate error response will be sent to the user. The password passed into the request body while creating the user needs to be a base 64 encoded value which will be decoded. Before creating the user in our database, this decoded password will be hashed using crypto library of node and this user with the hashed password will be created and saved on our database. Upon successful creation of the user, the information of unique ID created automatically on our database, first name, last name, age, gender and email id along with a newly created and issued JWT will returned to the user. This token now can be used to use any other end point of the API (token has a time to live of 60 minutes, hence can be used to make API calls only for one hour). Email is marked as a unique field on our mongoDB database as it will be the value used for login. Hence if while creating a user a duplicate email id is provided, an error response with an appropriate message will be sent back to the user. 

**2. GET: 167.99.228.2:3000/api/v1/login**

This end point is used to login an existing user into the API using email id and password. This is a get request, hence it will have no body. The email id and password required for login need to provided in the authorization header of the request (basic authentication). In order to provide the necessary login details the string of the format email_id:password which is base 64 encoded needs to be provided in the Authorization header. The API will then check for this header. If the header is not found, then an appropriate error response is provided sent back to the user, otherwise this header value is decoded and split the separate the email id and password. If all necessary information is not found an error response if sent, else a user with this email id is looked for in the database. If the email id is not found in the database, or the email id and provided password for it don't match to its entry in the database, an error response is sent, otherwise a successful response with logged in user information of user id, first name, last name, gender, email id, age along with a newly created JWT having a time to live of 60 minutes is returned to the user. This JWT can now be used to access any other endpoints of the API for up to one hour or till the user logs out. In order the compare passwords, the incoming password is hashed and compared to the hashed password stored in the database.

**3. GET: 167.99.228.2:3000/api/v1/users/<user_id>**

This end point is used to fetch information of a specific user having <user_id>. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to fetch the information you are requesting. This endpoint will first check if the provided user_id is of a valid mongoDB id format and if yes, then if the user is present in the database or not. If either of the conditions are violated an appropriate error response will be returned to user, else a successful response having user id, first name, last name, age, gender and email id will be sent back to the user. 

**4. GET: 167.99.228.2:3000/api/v1/users**

This end point is used to fetch all users in the database. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to fetch the information you are requesting. Upon hitting this end point, you will get a response of a list of all users in the database, each having its own id, first name, last name, age, gender and email id. There are some query parameters which can be used as a way to filter the results returned by this endpoint. All these query parameters are optional and can be provided in any combination as per need. The meaning and constraints on these query parameters are as listed below. If any constraint is violated after providing the query parameter, an appropriate error response will be sent back to the user.

- **firstName** : first name by which you wish to search for the user. Will also return results for partial string search. This value if present, should be alphabetic.  
- **lastName** : last name by which you wish to search for the user. Will also return results for partial string search. This value if present, should be alphabetic. 
- **email** : email id by which you wish to search for the user. This value if present, should be of correct email format. 
- **gender** : gender by which you wish to search for the user. This value if present, should be either male or female only. 

**5. PUT: 167.99.228.2:3000/api/v1/users**

This end point can be used to update user specific information. As discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to edit the user. Information of user id, first name, last name, age and gender can be passed into the body of this request in order to edit the user. All fields except the user id and optional. You may enter only the fields that you want to edit in the body of the request. The id, email id and password of the user cannot be modified. The id is a mandatory field in the request body, as it will be used to determine which record needs to be updated. If it is not provided then an appropriate error response will be sent back to the user. If any of the first name, last name, age or gender is provided in the body, we validate if the first name and last name are alphabetic values, if the age is an integer value and if the gender is male or female. If any of these conditions are violated an error response will be sent back to the user else we will proceed to check if the the supplied id is present in our database or not. If it is not present we will return an appropriate error response to the user, else we will go ahead and update the provided data in the record whose id is provided and return a successful response saying the the user is updated. If none of the values from among first name, last name, age and gender are provided in the request body, the endpoint will return an error response saying that no data is provided for update. 

**6. GET: 167.99.228.2:3000/api/v1/users/logout**

This end point can be used to logout a user for the API. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to logout of the API successfully. Since jsonwebtoken library does not allow the us to invalidate a valid token manually before it expires, we have used an approach using the node-cache library. Whenever a user wished to logout, first the validity of the token will be checked. If the token is still valid, then the token is put in the node-cache along with a time to live for it in the cache. The time to live on this cache entry is difference between the expiry time on the token and the system current time. This way if the user logs out of the API, the token will live in the cache till it expires and becomes invalid. As discussed earlier, when a user wished to use any endpoint other that login and signup, it will first go through the authentication middleware we have setup. Over there, before checking the validity of the token, we will check if the toke in present in our node cache or not. If it is found in the cache, used will be sent an error response saying that the user is logged out. If say the user logs out and after the TTL of the token on the cache is over, the token leaves the cache and the user now tries to use the API again using this token which was used for logout. In such a scenario, jsonwebtoken will return a response saying that the token is invalid since it has expired, which will in turn not allow the user to proceed without a login. This will happen because we set the TTL on the token entry in the cache as a time when the token will expire and become invalid. Hence either way, user will not be able to use the token once he/she logs out and will have to log back in. 
 
### `Authentication Methods`

For authentication on all endpoints except login and signup, we have used jsonwebtoken (JWT). This bearer token will be generated and returned the user on login or signup. This token then has to be used to process any other requests in the application (bearer Authorization header). Any created token will have a time to live of 60 minutes after which it will become invalid and cannot be used further for processing any requests. Upon expiry, user will have to login again and generate a new token for further use. Our API does not refresh tokens automatically on expiry. Upon logout, the token will be saved in node cache till it does not expire. If while hitting an endpoint, the token is found in this cache, the user will have to log in again to obtain a new token to access the necessary functionality.

    Authorization Header Value format: Bearer <token>

While logging into the API, basic Authorization header needs to be provided. This header value will be a string of format email_id:password which is base 64 encoded.

    Authorization Header Value format: Basic <base64encoded_email:password>

Signup does not require any Authorization header. However, the password supplied in the POST body for creating the users needs to be base 64 encoded.


### `Database Schema`

We have used MongoDB database for our application. The database resides on an Atlas cloud cluster. The database has a users collection/table which will store the following fields when a user is created.

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/db_schema.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/UsersServer/blob/master/images/db_schema.png)

- _id : This is the unique id generated by mongoDB automatically for the record entry. 
- firstName : First name of user
- lastName : Last Name of user 
- gender : User gender
- age : User age
- email : Email ID of user. This is a unique field, hence no two records can have the same email id (since it is used for user login)
- password : Hashed value of user password.



                    

 ## **Mobile Application**

### `For side heading`

//Use the below code for images

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/Login%20Screen.jpeg" width="200" height="395"><br>
[Login Screen](https://github.com/monesa-git/RideChatApp/blob/master/Images/Login%20Screen.jpeg)

//Images code ends here

1. Bullet 1

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

2.  Bullet 2

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

3. Bullet 3

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### `Side Heading 2`

> * Points
> * Points
> * Points
> * Points
> * Points

### `Side Heading 3`
- Points

- Points
