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

If you wish to extend the list of ADTs with a new custom ADT I suggest you to look at the [[demo|Demos#adtdemo]] ```Demo/Source/ADTDemo```
### New Class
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
```swift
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
    return new_term(Value<String>("a"), "char")
  }
  static public func b(_ :Term...)-> Term{
    return new_term(Value<String>("b"), "char")
  }
  static public func c(_ :Term...)-> Term{
    return new_term(Value<String>("c"), "char")
  }
  // ....
}
```
The static function are the generators, however you have to declare it in the constructor using the method ```add_generator(_ name: String, _ generator: (Term...)->Term, arity: Int = 0)```. In this way the ADT knows the generator and will use it for example for the inductive proof.

The function ```new_term(Term, String)``` is very **important** as it add to the term the typing overhead needed to the rest of the framework to work correctly.

Then if you wish to some operator the procedure is similar:

```swift
// A Simple custom ADT: Char
class Char: ADT{
  // ADT Constructor
  public init(){
    super.init("char") // name of your adt
    // add your generators with its arity (by default 0)
    self.add_generator("a", Char.a)
    self.add_generator("b", Char.b)
    self.add_generator("c", Char.c)
    // .....

    // add your operators, and its axioms and arity (by default 2)
    self.add_operator("==",Char.eq, [
      Rule(Char.eq(Variable(named: "x"),Variable(named: "x")), Boolean.True()),
      Rule(Char.eq(Variable(named: "x"),Variable(named: "y")), Boolean.False())
    ], ["char", "char"])
  }
  // generator functions always (Term...)->Term
  static public func a(_ :Term...)-> Term{
    return new_term(Value<String>("a"), "char")
  }
  static public func b(_ :Term...)-> Term{
    return new_term(Value<String>("b"), "char")
  }
  static public func c(_ :Term...)-> Term{
    return new_term(Value<String>("c"), "char")
  }
  // ....

  // Simple operator function (always (Term...)->Term)
  static public func eq(_ terms: Term...)->Term{
    return Operator.n("==",terms[0], terms[1])
  }
}
```

Again the operator is a static function ```(Term...)->Term``` as the generators and again you have to declare it in the constructor, however this time is more complex as you have to define also the axioms as list of [[Rules|Rule]], the syntax is ```add_operator(_ name: String, _ operator: (Term...)->Term, _ axioms: [Rule], _ footprint: [String])```. 

The [[footprint|Operator#footprint]] is the types that the operators take as input, e.g. for the natural add it will be ```["nat","nat"]```, if your operator take any type as input (as for example some operator of set) you can use the keyword ```"any"```.

Finally to end your ADT you need to implement 3 more functions:
```swift
class Char: ADT{
  //....
  // Goal to know if  a term belong to this adt (Goal result)
  public class override func belong(_ term: Term ) -> Goal {
    return term === Char.a() || term === Char.b() || term === Char.c()
  }

  // Print nicely your term
  public override func pprint(_ term: Term) -> String{
    if let v = (term as? Value<String>){
      return v.wrapped
    }
    return "?"
  }
}
```
The function ```belong``` is very important as permit to use your ADT to create complex [[logical expression|LogicKit-integration]], and it should generate a Goal that is capable to identify if a Term belong to your ADT. 

The function ```pprint``` is not really mandatory but is highly recommended as in this way you will be capable to [[print nicely|ADTManager-and-ADTm#pretty-print]] your term.

### ADTManager Integration

Once the class is created remember to integrate it to the ```ADTManager``` to be able to evaluate expression, pretty print it, etc, to do so:
```swift
ADTm["char"] = Char()
```
Now you are ready to use it!