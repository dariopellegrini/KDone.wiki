# Hash strategy

User's password are hashed by default using standard SHA512. This algorithm can be modified using `hashStrategy` configuration inside `userModule` DSL. It consists in a function which takes as input plaintext password and requires as output another string, that should be the hash of the password. In this way every password hashing logic can be managed by `hashStrategy` DSL.

```kotlin
userModule<User> {

   hashStrategy { password ->
      HashUtils.sha512(password)
   }
}
```