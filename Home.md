Welcome to the Node_users-management-service wiki!

This node micro-service allows to manage users creation/modification/deletion and token-based connection.

User model have basic attributes :

```js
{
    id: <integer>,
    lastname: <string>,
    firstname: <string>,
    password: <string>,
    adminPermission: <integer>
}
```

The attributes are ruled by strict formats :
* `lastname` and `firstname` should only have accented, lower and upper case letters, dashes and underscores. It should match the regex `^[a-zA-ZÀ-ÿ-_]+$`
* `username` should only have lower and upper case letters, numerics, dashes and underscores. It should match the regex : `^[a-zA-Z0-9-_]+$`
* `password` could have any characters but should be at least 8 characters length

# Installation

To install the micro-service, clone the repository in any directory :

```bash
git clone https://github.com/sprietNathanael/Node_users-management-service.git
```
You need node and npm installed. Then, install the node modules :

```bash
cd <git_repository>/src
npm install
```

# Usage

To start the micro-service, start the Node script :

```bash
node app.js
```
The server will listen on port 5801.

## Routes

The micro-service is based on REST API and basic CRUD routes. In addition, there are routes to manage token-based login / logout.

### GET /users

A `GET` request on `/users` route is used for getting a list of all the users.

#### Results

##### 200

The call to this route can never fail.
It returns an array of user objects without their passwords with the code **200**.

Exemple :

```js
[
  {
    id:1,
    firstname: "test",
    lastname: "test",
    username: "test1",
    adminPermission: 0
  },{
    id:1,
    firstname: "testT",
    lastname: "testT",
    username: "test2",
    adminPermission: 1
  }
]
```

### GET /users/\<`userId`\>

A `GET` request on `/users/<userId>` route is used for getting the user identified by `userId`.

#### Results

##### 400

It the `userId` is not a number, the request returns a result code **400**.

##### 404

If the user does not exist, the request returns a result code **404**.

##### 200

If the request is correct, it returns the user object without its password with the code **200**.

Exemple :

```js
{
  id:1,
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0
}
```

### POST /users

A `POST` request on `/users` route is used for creating a user.

#### Request Body 

The body of the request should enclose the user object without an id.

Exemple :

```js
{
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0
}
```

#### Results

##### 400

If at least one of the bodys'attribute is not correct or is missing, the request returns a result code **400** with the corresponding error message.

##### 201

If the request is correct, it returns the user object without its password with the code **201**.

Exemple :

```js
{
  id:1,
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0
}
```

### PUT /users/\<`userId`\>

A `PUT` request on `/users/<userId>` route is used for updating a user.

#### Request Body 

The body of the request should enclose the user object without an id.

Exemple :

```js
{
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0
}
```

#### Results

##### 400

If `userId` is not correct or at least one of the bodys'attribute is not correct or is missing, the request returns a result code **400** with the corresponding error message.

##### 404

If the user does not exist, the request returns a result code **404**.

##### 201

If the request is correct, it returns the user object without its password with the code **201**.

Exemple :

```js
{
  id:1,
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0
}
```

### DELETE /users/\<`userId`\>

A `DELETE` request on `/users/<userId>` route is used for deleting a user.

#### Results

##### 400

If `userId` is not correct, the request returns a result code **400** with the corresponding error message.
.

##### 404

If the user does not exist, the request returns a result code **404**.

##### 200

If the request is correct, it returns  the code **200**.

### POST /login

A `POST` request on `/login` route is used to try to login.

#### Request Body 

The body of the request should enclose the username and the password

Exemple :

```js
{
  username: "test1",
  password: "testtest"
}
```

#### Results

##### 400

If the format of username or/and the password is not correct , the request returns a result code **400** with the corresponding error message.

##### 401

If the username / password couple does not exist, the request returns a result code **401** with the corresponding error message.

##### 201

If the request is correct, it returns the user object without its password and with a token, with the code **201**.

Exemple :

```js
{
  id:1,
  firstname: "test",
  lastname: "test",
  username: "test1",
  adminPermission: 0,
  token: <token>
}
```

### POST /tryToken

A `POST` request on `/tryToken` route is used to try a token validity.

#### Request Body 

The body of the request should enclose the username and the token to try

Exemple :

```js
{
  username: "test1",
  token: <token>
}
```

#### Results

##### 400

If the format of username or/and the token is not correct , the request returns a result code **400** with the corresponding error message.

##### 401

If the username / token is not correct, or the token expired, the request returns a result code **401** with the corresponding error message.

##### 200

If the token is correct, it returns the code **200**.


### POST /logout

A `POST` request on `/logout` route is used to logout a user and thus destroy a token.

#### Request Body 

The body of the request should enclose the username and the token to logout
Exemple :

```js
{
  username: "test1",
  token: <token>
}
```

#### Results

##### 400

If the format of username or/and the token is not correct , the request returns a result code **400** with the corresponding error message.

##### 404

If the username / token is not correct, the request returns a result code **404** with the corresponding error message.

##### 200

If the token is correct, it returns the code **200**.