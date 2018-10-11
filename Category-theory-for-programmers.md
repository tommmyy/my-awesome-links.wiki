# Category: The Essence of Composition

- Category is a set of Objects and their morphisms (functions, arrows) between those objects.
- Essence of categories are *compositions* of arrows.

## Properties
- Associativity: `(f . g) . h === f . (g . h) === f . g . h`
- Identity: 
  - `f . ID = f`
  - `ID . f = f`


## 1. 4. Exercises
```js
R.identity
x => x

R.o
f => g => x => f(g(x))

R.o(R.inc, R.identity)(x) === R.inc(x)
```