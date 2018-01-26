# How to add property to object based on its other properties

```js
const add1ToX = R.compose(R.add(1), R.prop('x'))
const computeY = R.converge(R.assoc('y'), [add1ToX, R.identity]);

computeY({x: 1}); // {x: 1, y: 2}
```

* [Building Redux-like reducers](https://goo.gl/LeW5bx) - In Ramda REPL
* https://goo.gl/Ceg2rQ

