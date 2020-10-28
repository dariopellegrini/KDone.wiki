KDone let to configure privacy consents that users can compile, read and update.

### Paragraphs
Privacy contents are made by paragraph. Each paragraph can represents only test or a possible selection for user, typically to express a consent on a privacy aspect (i.e. terms and conditions consent).  
To activate privacy feature on a user, add privacy configuration inside `userModule` DSL.
```kotlin
privacy(
   paragraph("Privacy introduction", "This is a privacy introduction", "privacy_introduction"), 
   paragraph("Privacy 1", "This isa a selectable paragraph that must be responded true", "privacy1") {
        selectable = true
        mustBeAnswered = true
        mustBeAccepted = true
   },
   paragraph("Privacy 2", "This is a selectable paragraph that must be responded true or false", "privacy2") {
        selectable = true
        mustBeAnswered = true
        mustBeAccepted = false
   },
   paragraph("Privacy 3", "This isa a selectable paragraph that can be optionally responded true or false.", "privacy3") {
        selectable = true
        mustBeAnswered = false
        mustBeAccepted = false
   },
   paragraph("Privacy end", "End of privacy", "privacy_end")
)
```