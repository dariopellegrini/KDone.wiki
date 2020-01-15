# Roles and Authorizations

A model which inherits from `KDoneUser` has a `role` attributes that represents user role.  
Using roles it's possible to manage different authorization levels on each model or user model.

## Model authorization

Authorization are configure inside `module` DSL.  
There are 3 type of permissions: `create`, `read`, `update` and `delete`.  
Roles can be customise and are represented by the `role` attribute in user model. Other than those, there are 3 standard roles:
- `guest` which represents the user not authenticated.
- `registered` which represents the generic authenticated user, without a specific role.
- `owner` which represent the owner of the resource.

In code authorizations are configured using a proper DSL

```kotlin
module<Game>("games") {

   authorizations {
      guest(read) // guest can read list of games

      registered(create, read) // registered can create a game and read list of games

      owner(read, update) // owner can read his games list and update his game

      "admin".can(create, read, update, delete) // admin can create, read, update and delete all games

      "officer".can(read, update) // officer can read and update games all games
   }
}
```

If authorizations are configured, each API request will be checked thought Bearer Authentication token. If authorization check is passed, the API call is performed normally. Otherwise a 401 error code will be thrown.