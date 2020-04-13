KDone supports DTO pattern, that allows to control API's input and output data. It is possible to specify output model of read operations and input model of create and update operations.
To configure DTO, add `dto` inside `module` configuration closure

```kotlin
module<Game>("games") {
...

   dto {
      ...
   }
}
```

### Read
Let's say we have API configured for this model:
```kotlin
data class Game(
    val name: String,
    val players: Int? = 1,
    val image: ResourceFile? = null): Identifiable()
```

If we call a GET API, the result will be
```json
  {
    "name": "Days Gone",
    "players": 1,
    "image": {
      "url": "https://dariopellegrini.ams3.digitaloceanspaces.com/kdone/game/1578676851711aozI0SMf9C-Days-Gone-768x432.jpg",
      "mimeType": "image/jpeg"
    },
    "_id": "5e18b27480c3a94962fa09a9"
  }
```

Now we would like to specify a custom model for GET APIs, different by the previous one, such as the output has only `name` and `players` parameters.

This can be achieved configuring KDone DTO.

First create the desired model

```kotlin
data class GameOutput(val name: String, val players: Int)
```

Then configure inside `dto`

```kotlin
dto {
   read<GameOutput> {
      game ->
      GameOutput(game.name, game.players)
   }
```

Inside `read` DSL is specified the rule used to go from `Game` to `GameOutput`. It is possible to omit the rule and KDone will make the transfer automatically, using the classes attributes' name.
```kotlin
dto {
   read<GameOutput>()
}
```

Now each KDone GET API for `Game` model will have the desired output.
```json
{
    "name": "Days Gone",
    "players": 1
}

```

### Create
Create DTO works opposite from read one: it is possible to specify the input model of create APIs, in order to control the JSON parameters of POST calls.

Again let's take as example `Game` class, defined previously.
We would like to let POST specify only parameter `name`.  

To do this start creating a model
```kotlin
data class GameInput(val name: String)
```

Then configure create DTO
```kotlin
create<GameInput> {
   gameInput ->
   Game(gameInput.name, 1, null)
}
```

The rule is used to go from `GameInput` to `Game`.

Like for read DTO, it is possible to omit the rule and let KDone perform an automatic transfer from `GameInput` to `Game` using classes attributes' names.

Now POST supported body will be
```json
{
   "name":"Days Gone"
}
```