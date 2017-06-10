As already introduced in the [[ADT|ADT]] page the operator is nothing else of a function ```(Term...)->Term``` that create a new term containing the expression wanted. 
To do so there is an helper struct called ```Operator```, that can create a new expression, evaluate it, pretty print it and extract their foot print:
```swift
public struct Operator{
  public static func n(_ name: String, _ operands: Term...)-> Term // create a new expression
  public static func get_name(_ expression: Term) -> String // return the name of the operator 
  public static func arity(_ expression: Term) -> Int // return the arity of the operator
  public static func is_operator(_ expression: Term) -> Bool // check if the expression is really an operation
  public static func eval(_ expression: Term) -> Term // evaluate the sub term of the expression 
  public static func pprint(_ expression: Term) -> String // pretty print the operator 
  public static func get_footprint(_ expression: Term) -> OperatorFootprint // return the footprint of the expression
}
``` 

As *ProofKit* is typed the footprint of the operator is used to distinguish which axioms should be used to evaluate the expression (as ```nat + nat``` is different from ```int + int```)

## Footprint
The operator footprint is represented by the structure ```OperatorFootprint``` that is both ```Hashable``` and ```CustomStringConvertible```. 

It contains the input types of the operator (as well as its name), in such way is possible to implement the same operator for different ADTs. 
However you should never use this struct directly as is already used internally from the class ```ADT``` (when calling the method ```add_operator```) and ```ADTManager```.

## Simplified syntax
Few operators have a simplified syntax (by the overloading of the swift operators):

|Operation| Symbol| Supported types|
|---------|:-----:|----------------|
|sum      |+      |Nat, Integer    |
|diffrence|-      |Nat, Integer    |
|multiply |*      |Nat, Integer    |
|divide   |/      |Nat, Integer    |
|equal    |==     |All types       |
|great    |>      |Nat, Integer    |
|less     |<      |Nat, Integer    |
|and      |&amp;&amp;|Boolean      |
|or       |&#124;&#124;|Boolean    |

Different syntax:
```swift
let exp1 = Nat.add(Nat.n(3), Nat.n(4))
let exp2 = Nat.n(3) + Nat.n(4)
```
The two expressions are equivalent.