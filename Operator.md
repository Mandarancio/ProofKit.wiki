As already introduced in the [[ADT|ADT]] page the operator is nothing else of a function ```(Term...)->Term``` that create a new term containing the expression wanted. 
To do so there is an helper struct called ```Operator```, that can create a new expression, evaluate it, pretty print it and extract their foot print:
```swift
public struct Operator{
  public static func n(_ name: String, _ operands: Term...)-> Term
  public static func get_name(_ expression: Term) -> String
  public static func arity(_ expression: Term) -> Int
  public static func is_operator(_ expression: Term) -> Bool
  public static func eval(_ expression: Term) -> Term
  public static func pprint(_ expression: Term) -> String
  public static func get_footprint(_ expression: Term) -> OperatorFootprint
}
``` 
## Footprint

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