It's possible to use the ADT and its terms to create interesting logical expression to use with *LogicKit*, few examples are available in the [[demo section|Demos#goaldemo]].

In particular the functions that make it possible are ```ADTm.geval(Term, Term)``` and ```ADT.belong(Term)``` however you will not call it directly as some user friendly syntax:

|Syntax| Semantic| Function called|
|---|---|----|
|```Term ∈ ADT.Type: Goal```|  Term in ADT|```ADT.belong(Term)```|
|```Term < ADT.Type: Goal```|  Term in ADT|```ADT.belong(Term)```|
|```Goal => Goal: Goal```| Goal such that Goal |```Goal && Goal```|
|```Term <-> Term: Goal```| evalue(Term) equal to evalue(Term) | ```ADTm.geval(Term, Term)```|

Using this syntax is possible for example to write expression such as ``` x ∈ Nat && y ∈ Nat : (x+y) = 6  && (x<y)```:

```swift
let x = Variable(named: "x")
let y = Variable(named: "y")

// x,y ∈ Nat => (x+y) < 9 && x<y
let goal = x ∈ Nat.self &&  y ∈ Nat.self => (x+y) <-> Nat.n(6) && (x<y) <-> Boolean.True()
// NOTE < can be used instead of ∈

for sol in solve(goal).prefix(3){ // NOTE .prefix(N) is used to stop the research of possible solution after N found
  let rsol = sol.reified()
  print(" x: \(ADTm.pprint(rsol[x]), y: \(ADTm.pprint(rsol[y]))")
}

```

Resulting in:

```
 x: 0, y: 6
 x: 1, y: 5
 x: 2, y: 4
```

