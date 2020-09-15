ProofKit is an ADT toolkit and Proof verifier based on [LogicKit](https://github.com/kyouko-taiga/LogicKit).
In this wiki you will found example and information on how to use it.

## Setup your project
If you wish to use to use *ProofKit* in your project, your ```package.swift``` should look like this:

```swift
import PackageDescription

let package = Package(
    name: "YourPackageName",
    dependencies: [
        // Dependencies declare other packages that this package depends on.
        .package(
            url: "https://github.com/Mandarancio/ProofKit.git",
            .branch("master")
        ),
    ],
    targets: [
        .target(
            name: "YourPackageName",
            dependencies: ["ProofKit"]),
        .testTarget(
            name: "YourPackageNameTests",
            dependencies: ["YourPackageName"]),
    ]
)
```

In this way you will depends from both *ProofKit* and *LogicKit*.

