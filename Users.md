# Users

In KDone users are a particular type of model. To create a model for user, inherit from `KDoneUser`.

```kotlin
data class User(override var username: String,
                override var password: String?,
                val name: String,
                val surname: String,
                val nickname: String)
```

> Attribute `password`is optional cause other type of authentication other that username and password are supported.

Inside `startKDone`function run
```kotlin
startKDone(
        port = System.getenv("PORT")?.toInt() ?: 23146,
        mongoURL = "mongodb://localhost:27017/games",
        jwtConfig = JWTConfig(JWT.secret)) {

        userModule<User> {
        }
}
```

This opens API for authentication and CRUD on User model:

- Login API
- Create API
- Get API
- Patch API
- Delete API
- Logout API

