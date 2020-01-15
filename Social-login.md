# Social login

Login via password is not the only login supported by KDone.  
Apple, Google and Facebook login are supported through ùserModule` DSL.

## Apple

In order to configure login with Apple, app [bundle ID](https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids) must be specified in `apple` configuration function inside the DSL function.

```kotlin
userModule<User> {
   apple("<bundleID>")
}
```

This will open a single API for signup and login. KDone will use e-mail provided by Apple as username and will recognize if that username is already sign up or not.

Endpoint `apple/access`

Method `POST`

Body
```json
{
   "username":"giovanni.games@icloud.com",
   "name": "Giovanni",
   "surname": "Games",
   "nickname": "giovannigames"
}
```
Request headers
```
appleToken: <Apple token from sign in with Apple>
appleId: <Apple ID from sign in with Apple>
```

Result headers
```
Authorization: <token>
```

Result body
```json
{
   "username":"giovanni.games@icloud.com",
   "name": "Giovanni",
   "surname": "Games",
   "nickname": "giovannigames",
   "_id": "5dfbaa6f82ec6d71f9b2201d",
   "role": null,
}
```