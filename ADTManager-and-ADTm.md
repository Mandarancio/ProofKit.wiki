The ```ADTManager``` class is accessible trough the object ```ADTm``` available importing *ProofKit*.
This object knows all the available ADTs and is capable to evaluate expressions (resolving it using its axioms) and print nicely your terms.

You can add or access the ADTs by:
```swift
ADTm["MyADT"] = MyADT() // adding a custom adt to the ADT manager.
let nat = ADTm["nat"] // retriving an existing adt.
```

