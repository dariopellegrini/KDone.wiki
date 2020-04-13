KDone supports DTO patters, that allows to control API's input and output data. It is possible to specify output model of read operations and input model of create and update operations.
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

Inside `read` DSL is specified the rule used to go from `Game` to `GameOutput`. It is possible to omit the rule and KDone will try to make the transfer automatically, using the classes attributes' name.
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