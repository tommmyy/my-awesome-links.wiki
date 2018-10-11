# Category: The Essence of Composition

- Category is a set of Objects and their morphisms (functions, arrows) between those objects.
- Essence of categories are *compositions* of arrows.

## 1. 4. Exercises
```js
R.identity
x => x

R.o
f => g => x => f(g(x))

R.o(R.inc, R.identity)(10) === R.o(R.identity, R.inc)(x)
```