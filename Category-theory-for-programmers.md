# Category: The Essence of Composition

- Category is a set of Objects and their morphisms (functions, arrows) between those objects.
- The essence of categories is *compositions* of arrows.

## Properties
1. Associativity: `(f . g) . h === f . (g . h) === f . g . h`
2. Identity: 
  - `f . id = f`
  - `id . f = f`

Why identity? Why number zero? Romans did not have a concept of _nothing_ in their math. So they were not able to develop algebra (in contrast to Arabs). 
High-order functions are the algebra in FP. That is what make symbolic manipulation of functions possible.

- Composition - as the people we need to solve both simple and few problems. 
- Rule 7 +- 2


## 1. 4. Exercises
```js
R.identity
x => x

R.o
f => g => x => f(g(x))

R.o(R.inc, R.identity)(x) === R.inc(x)

// Directed graph is a cateory if there is a path from every node to every node - souvislý graf.
```

# Types

- `Set` - category of sets where every object is an set and every arrow is an morphism between sets.
- ⊥ means `bottom` = _non-terminating computation_. It is the hack of computer languages - every set has this _bottom_ value - `Boolean = {True, False, ⊥}`. `Undefined` in JS.

## Examples of types
- Empty set 
  - `Void` in Haskell
  - `absurd :: Void -> y
    - function that cannot be called - you cannot call function wíth no value (value that represents nothing is the value) 
- Singleton set
  - type that consists only of one value