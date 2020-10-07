# **UsersInfo**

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

This endpoint is used to create and login a new user into the system. A user needs to sign up with application in order to access any functionality it offers. In order to sign in, they need to provide user first name, last name, age, gender, email id and password in the POST body of the request. The user will be created only if the first name and last name are alphabetic values, age is an integer value, email id is of the correct format, gender is either Male or Female and all the fields specified earlier are part of the body of the request, otherwise an appropriate error response will be sent to the user. The password passed into the request body while creating the user needs to be a base 64 encoded value which will be decoded. Before creating the user in our database, this decoded password will be hashed using crypto library of node and this user with the hashed password will be created and saved on our database. Upon successful creation of the user, the information of unique ID created automatically on our database, first name, last name, age, gender and email id along with a newly created and issued JWT will returned to the user. This token now can be used to use any other end point of the API (token has a time to live of 60 minutes, hence can be used to make API calls only for one hour). Email is marked as a unique field on our mongoDB database as it will be the value used for login. Hence if while creating a user a duplicate email id is provided, an error response with an appropriate message will be sent back to the user. 

**2. GET: 167.99.228.2:3000/api/v1/login**

This end point is used to login an existing user into the API using email id and password. This is a get request, hence it will have no body. The email id and password required for login need to provided in the authorization header of the request (basic authentication). In order to provide the necessary login details the string of the format email_id:password which is base 64 encoded needs to be provided in the Authorization header. The API will then check for this header. If the header is not found, then an appropriate error response is provided sent back to the user, otherwise this header value is decoded and split the separate the email id and password. If all necessary information is not found an error response if sent, else a user with this email id is looked for in the database. If the email id is not found in the database, or the email id and provided password for it don't match to its entry in the database, an error response is sent, otherwise a successful response with logged in user information of user id, first name, last name, gender, email id, age along with a newly created JWT having a time to live of 60 minutes is returned to the user. This JWT can now be used to access any other endpoints of the API for up to one hour or till the user logs out. In order the compare passwords, the incoming password is hashed and compared to the hashed password stored in the database.

**3. GET: 167.99.228.2:3000/api/v1/users/<user_id>**

This end point is used to fetch information of a specific user having <user_id>. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to fetch the information you are requesting. This endpoint will first check if the provided user_id is of a valid mongoDB id format and if yes, then if the user is present in the database or not. If either of the conditions are violated an appropriate error response will be returned to user, else a successful response having user id, first name, last name, age, gender and email id will be sent back to the user. 

**4. GET: 167.99.228.2:3000/api/v1/users**

This end point is used to fetch all users in the database. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to fetch the information you are requesting. Upon hitting this end point, you will get a response of a list of all users in the database, each having its own id, first name, last name, age, gender and email id. There are some query parameters which can be used as a way to filter the results returned by this endpoint. All these query parameters are optional and can be provided in any combination as per need. The meaning and constraints on these query parameters are as listed below. If any constraint is violated after providing the query parameter, an appropriate error response will be sent back to the user.

- **firstName** : first name by which you wish to search for the user. Will also return results for partial string search. This value if present, should be alphabetic.  
- **lastName** : last name by which you wish to search for the user. Will also return results for partial string search. This value if present, should be alphabetic. 
- **email** : email id by which you wish to search for the user. This value if present, should be of correct email format. 
- **gender** : gender by which you wish to search for the user. This value if present, should be either Male or Female only. 

**5. PUT: 167.99.228.2:3000/api/v1/users**

This end point can be used to update user specific information. As discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to edit the user. Information of user id, first name, last name, age and gender can be passed into the body of this request in order to edit the user. All fields except the user id and optional. You may enter only the fields that you want to edit in the body of the request. The id, email id and password of the user cannot be modified. The id is a mandatory field in the request body, as it will be used to determine which record needs to be updated. If it is not provided then an appropriate error response will be sent back to the user. If any of the first name, last name, age or gender is provided in the body, we validate if the first name and last name are alphabetic values, if the age is an integer value and if the gender is Male or Female. If any of these conditions are violated an error response will be sent back to the user else we will proceed to check if the the supplied id is present in our database or not. If it is not present we will return an appropriate error response to the user, else we will go ahead and update the provided data in the record whose id is provided and return a successful response saying the the user is updated. If none of the values from among first name, last name, age and gender are provided in the request body, the endpoint will return an error response saying that no data is provided for update. 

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

### 1. Login Screen

The screenshot as shown above is the login screen and we have two buttons in the screen which is the sign in and the sign up button

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/sigin_page.jpg" width="200" height="395"><br>
[Login Screen](https://github.com/rojatkaraditi/UsersServer/blob/master/images/sigin_page.jpg)

`Design`

In the login screen, there are four components. One is for entering the username and the other is for entering the password. If the user clicks on the login button then the user will be logged in after checking the credentials. This screen has a signup component where the user will be redirected to the signup screen explained in the next section.

`Implementation`

> * The user can enter his username and password and login from this screen.
> * Clicking on the signup button will redirect the user to the signup screen as shown in the screenshot below
> * If the username and password are incorrect then incorrect username and password error will be thrown.
> * The details about the api and its information details can be found at "this link".

`System Design`

The API regarding the login screen is mentioned in the above sections. Once the user logs in then the username:password is converted to base64 and checked in the header for the authentication. If the user logs in successfully then he/she will get a token key. This token key is used everywhere in the application and used to get the response until the session times out. The token key is saved in shared preferences. Once the user opens the application the system will check for existing token key in the shared preference. If a token key is available then the system will check if the token key is valid or not as explained in the above section. If the token key is valid then the user will be redirected the user lists page or it throws an error saying that session is expired. Please log in again.

### 2. SignUp Screen

The screenshot as shown above is the sign up screen.

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/signUp_page.jpg" width="200" height="395"><br>
[Sign Up Screen](https://github.com/rojatkaraditi/UsersServer/blob/master/images/signUp_page.jpg)

`Design`

In the sign up screen the user has to enter their details and a new user login will be created.

`Implementation`

1. The user needs to enter the details in the screen.
2. Age should be a valid number.
3. Password length should be min 6 and max of 20 letters.
4. The email id is unique here so if the user enters a different email id then a duplicate email id error will be thrown. 

When the user clicks on sign up then all the above validations will be done and if all the information is then the user information will be saved in the database and the user will be redirected to the users list page.

`System Design`

The API regarding the sign up screen is mentioned in the above sections. Once the user enters his/her details a proper validation will take place and the user will be redirected to the user activity page. Once the user enters the password then the password will be enoded to the 64 bit and saved to the database. The saving mechanism and the API are explained in the above sections.

### 3. UserListInfo Activity

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/user_list_page.jpg" width="200" height="395"><br>
[User List Info](https://github.com/rojatkaraditi/UsersServer/blob/master/images/user_list_page.jpg)

The UserInfo activity screen looks like as shown in the above screenshot.

`Design`

In the UserInfo activity screen, all the users present in the database are displayed with their first name, last name, gender, email, and age.
There are filters present for the users.

`Implementation`

> * The list of users is displayed on this screen.
> * The logged in user can filter the other users based on their first name, last name, email, and their gender.
> * From the left navigation bar the user can see his/her profile and email id.

The below screenshot shows how the navigation bar is displayed. 

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/sideBar_page.jpg" width="200" height="395"><br>
[Navigation Bar](https://github.com/rojatkaraditi/UsersServer/blob/master/images/sideBar_page.jpg)

It has two buttons one is the profile and the other one is the logout.
> * Clicking on logout will logout from the app. (the session is ended and the token key is deleted)
> * Clicking on the profile will go to the profile activity as shown in the below screenshot.

<img src="https://github.com/rojatkaraditi/UsersServer/blob/master/images/edit_profile_page.jpg" width="200" height="395"><br>
[Edit Profile Screen](https://github.com/rojatkaraditi/UsersServer/blob/master/images/edit_profile_page.jpg)

> * All the information of the user is displayed in this screen
> * Clicking on the edit profile enables the user to edit his/her details.
> * The user is allowed to edit his personal information such as first name, last name, gender and age.
> * The email of the user is unique so the user cannot edit their email.

`System Design`

The API regarding the login screen is mentioned in the above sections. First using the token in the shared preference list of users is got from the API's. If the token is expired then the user will be redirected to the sign-in screen. Clicking on the logout in the sidebar will delete the token from the shared preference and the user has to login in again to go back to the user list screen. Clicking on the edit profile button allows the user to edit his/her personal information as mentioned above.


4. ## **External Links**
**_Source code_**
https://github.com/rojatkaraditi/UsersServer/tree/master/App4

**_Youtube Video_**
https://youtu.be/5qNh-Ms-AqI

