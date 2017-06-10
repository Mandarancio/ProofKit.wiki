In *ProofKit* you can already find many useful ADTs, here the list:

|ADT|Generators|Simplify|Operators|
|---|----------|-----------|---------|
|Boolean|```True() False()```|```n(Bool)```|```not(x) and(x,y) or(x,y)```|
|Nat|```zero() succ(x)```|```n(Int)```|```add(x,y) mul(x,y) pre(x) sub(x,y) div(x,y) mod(x) lt(x,y) gt(x,y) eq(x,y) gcd(x,y) ```|
|Integer|```int(x,y)```|```n(Int)```|```add(x,y) mul(x,y) sub(x,y) div(x,y) abs(x), normalize(x) lt(x,y) gt(x,y) eq(x,y) sign(x) ```|
|[Multiset](https://en.wikipedia.org/wiki/Linked_list)|```empty() cons(first, rest)```|```n([Term])```|```first(x) rest(x) contains(x,y) size(x) concat(x,y) removeOne(x,y) removeAll(x,y) eq(x,y)```|
|[Set](https://en.wikipedia.org/wiki/Set_%28abstract_data_type%29)|```empty() cons(first, rest)```|```n([Term])```|```union(x,y) subSet(x,y) intersection(x,y) difference(x,y)  contains(x,y) size(x) rest(x) first(x) removeOne(x,y) removeAll(x,y) eq(x,y) norm(x) insert(x,y)```|
|Sequence|```empty(), cons(value,index,rest)```|```n([Term])```|```push(value,rest), getAt(sequence, index), setAt(sequence, index, value) size(sequence)```|

## Usege of an ADT
To use and ADT is qute simple:

```swift
import ProofKit

let a = Nat.succ(Nat.zero()) // 1
let b = Nat.succ(Nat.succ(a)) // 3

print("\(ADTm.pprint(a+b))" -> \(ADTm.pprint(ADTm.eval(a+b)))")
//(1 + 3) -> 4

let exp = Nat.gcd(Nat.n(12), Nat.n(16))

print("\(ADTm.pprint(exp))" -> \(ADTm.pprint(ADTm.eval(exp)))")
//(12 gcd 16) -> 4
```

## Simplify generator

While generators and operators are the natural way to implement and use the ADT, for simpler generation of complex terms simplified generator are added, for example:
```swift 
let a = Nat.n(5) //instead of Nat.succ(Nat.succ(Nat.succ(....
let b = Set.n([Nat.n(1), Nat.n(2), Nat.n(4), Nat.n(5)]) // insead of Set.cons(Nat.n(5), Set.cons(Nat.n(4), ...
let c = Integer.n(-3) // instead of Integer.int(2,5) or Integer.int(0,3)
```

## Create a new ADT

If you wish to extend the list of ADTs with a new custom ADT I suggest you to look at the demo Demo/Source/ADTDemo

First you have to implement the new ADT class, that should inherit from ADT, for example if you wish add the Char ADT class (that is nothing else that a long enumeration of characters:

```swift 
import LogicKit
import ProofKit

// A Simple custom ADT: Char
class Char: ADT{
  // ADT Constructor
  public init(){
    super.init("char") // name of your adt
  }
}
```

Then you should add some generators:
```
class Char: ADT{
  // ADT Constructor
  public init(){
    super.init("char") // name of your adt
    // add your generators with its arity (by default 0)
    self.add_generator("a", Char.a)
    self.add_generator("b", Char.b)
    self.add_generator("c", Char.c)
    // ....
  }
  // generator functions always (Term...)->Term
  static public func a(_ :Term...)-> Term{
    return Value<String>("a")
  }
  static public func b(_ :Term...)-> Term{
    return Value<String>("b")
  }
  static public func c(_ :Term...)-> Term{
    return Value<String>("c")
  }
  // ....
}
```
The static function are the generators, however you have to declare it in the constructor using the method ```add_generator(_ name: String, _ generator: (Term...)->Term, arity: Int = 0)```. In this way the ADT knows the generator and will use it for example for the inductive proof.

