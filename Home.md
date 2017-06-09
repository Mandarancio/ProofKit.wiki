ProofKit is an ADT toolkit and Proof verifier based on [LogicKit](https://github.com/kyouko-taiga/LogicKit).
In this wiki you will found example and information on how to use it.

## Setup your project
If you wish to use to use *ProofKit* in your project, your ```package.swift``` should look like this:

```swift
import PackageDescription

let package = Package(
    name: "YOUR_PROJECT_NAME",
    targets: [
   	  Target(name: "YOUR_PROJECT_NAME"), // or whatever is your project name
      ],
    dependencies: [
        .Package(url: "https://github.com/kyouko-taiga/LogicKit",
                 majorVersion: 0),
        .Package(url: "https://github.com/Mandarancio/ProofKit",
                 majorVersion: 0),
    ]
)
```

In this way you will depends from both *ProofKit* and *LogicKit*.

