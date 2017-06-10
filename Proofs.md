To proof your conjecture you can use the following tools:

|Name|Call|Status|
|----|----|------:|
|reflexivity|```Proof.reflexivity(Term) -> Rule```| **tested**|
|symmetry |```Proof.symmetry(Rule) -> Rule``` |**tested** |
|transitivity |```Proof.transitivity(Rule, Rule) -> Rule```| **tested**|
|substitution|```Proof.substitution(Rule, Variable, Term) -> Rule```| **tested**|
|substitutivity|```Proof.substitutivity((Term...)->Term, [Term], [Term]) -> Rule```| **tested**|
|inductive|```Proof.inductive(Rule, Variable, ADT, [String:(Rule...)->Rule])```| - |

An example of how to use it is available in the [[demo|Demos#eqproofdemo]].

## How to proof something 

If you want to create your own induction proof, here are the steps to follow:

1. You have to retrieve the axioms that you will need.

 ```swift
  let ax0 = ADTm["nat"].a("+")[0]
  let ax1 = ADTm["nat"].a("+")[1]
 ```
2. Write the conjecture you want to verify.

 ```swift
 // We try to proof that succ(0) + x = suc(x)
 let conj = Rule(
   Nat.add(Nat.succ(x: Nat.zero()), Variable(named:"x")),
   Nat.succ(x: Variable(named: "x"))
 )
 ```

3. **For each** generators you have to verify the initial case and
the higher rank. Here we have just one generator!

 ```swift
 // Initial case
 func zero_proof(t: Rule...)->Rule{
   let ax0 = ADTm["nat"].a("+")[0]
   // s(0)+0 = s(0)
   return Proof.substitution(ax0, Variable(named: "x"), Nat.succ(x: Nat.zero()))
 }
```
```swift
// Higher rank
 func succ_proof(t: Rule...)->Rule{
   let ax1 = ADTm["nat"].a("+")[1]
   // s(0) + s(y) = s(s(0) + y)
   let t2 = Proof.substitution(ax1, Variable(named: "x"), Nat.succ(x: Nat.zero()))
   // s(s(0) + x) = s(s(x))
   let t3 = Proof.substitutivity (Nat.succ, [t[0]])
   // s(0) + s(y) = s(s(y))
   return Proof.transitivity(t2, t3)
 }
 ```

4. Now we can call out our function to know if steps are good.

 ```swift
 do {
   let teo = try Proof.inductive(conj, Variable(named: "x"), ADTm["nat"], [
     "zero": zero_proof,
     "succ": succ_proof
   ])
   print("Indcutive result: \(teo)")
 }
 // If the induction failed
 catch ProofError.InductionFail {
   print("Induction failed!")
 }
 ```

 If the induction doesn't fail means that the conjecture is proved! 