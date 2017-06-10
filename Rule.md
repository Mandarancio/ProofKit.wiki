The struct rule is the one that represents axioms, theorems and conjectures.     
It is composed in left and right components (both Term) and implement both a function to applay the rule and one to *pretty print* it.
To create the rule ```x+0=x``` simply:

```swift
 1> let r = Rule(
      Nat.add(Variable(named: "x"), Nat.zero()), // left component
      Variable(named: "x"), // right component
      Boolean.True() // optional Boolean condition (default: Boolean.True())
    )
```

Print the rule:

```swift
 2> print(r)
x + 0 = x
```
Apply it:
```swift
 3> let g : Goal = r.applay(Nat.n(4) + Nat.zero(), Variable(named: x)) // create goal (4+0) to applay rule
 4> let res : Term = get_result(g,x) //function solve goal and return the substitution of x
 5> print(ADTm.pprint(res))
4
```

