The ```ADTManager``` class is accessible trough the object ```ADTm``` available importing *ProofKit*.
This object knows all the available ADTs and is capable to evaluate expressions (resolving it using its axioms) and print nicely your terms.

## Pretty Print
To nicely print any term (of a known ADT) using the ADTm object:
```swift
import LogicKit

let term = Nat.n(1) + Nat.n(4) 
print(term) // normal print
print(ADTm.pprint(term)) // pretty print
``` 
The output of this program will be the following:
```
["type":"operator", "name":"+", "0":["type":"nat", "value":["succ": ["type":"nat", "value": 0]]]], "1":[...
(1 + 4)
```
As you can see the non pretty output is quite messy as the data structure is some how more complex by the presence of the typing (without type ```"0":["succ":0], "1":["succ":["succ":["succ":["succ":0]]]]```).

## Universal Evaluation

The ADTm object is not only capable of printing term and expression but also to solve it:

```swift
import LogicKit

let a = Nat.n(1) // 1
let b = MultiSet.n([Nat.n(1), Nat.n(2), Nat.n(1)]) // [1, 2, 1]
let exp = MultiSet.size(b) - a //size(b) - a
let res = ADTm.eval(exp)
print("\(ADTm.pprint(exp)) => \(ADTm.pprint(res))")
```
The output will be:
```
size([1, 2, 1]) - 1 => 2
```


## Add and retrieve ADT
You can add or access the ADTs by:
```swift
ADTm["MyADT"] = MyADT() // adding a custom adt to the ADT manager.
let nat = ADTm["nat"] // retriving an existing adt.
```
