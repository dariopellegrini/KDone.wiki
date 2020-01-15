# Login

Once configured a `userModule` the Login API will be opened.

Endpoint `users/auth/login`

Method
```
POST
```

Body
```json
{
   "username":"giovanni.s@games.com",
   "password":"password"
}
```

Result
```json
{
  "username": "giovanni.s@games.com",
  "name": "Giovanni",
  "surname": "S",
  "nickname": "giovanni",
  "_id": "5dfcc140853ff45b598fd383",
  "role": null
}
```

Header token
```
Authorization: <token>
```