Dot expressions in Khepri create a partially applied accessor expression:

```
var getX := .x; // can also write `(.x)`

getX {'x': 3}; // 3
```

### Chaining
Multiple dot expressions can be chained together. A dot expression must start with a member expression (either computed or static), but may contain any number of additional accessor and call expressions.

```
var nestedAccessor := .(0).x.(0);
nestedAccessor [ { x: [ 1, 2, 3 ] } ]; // 1

var callFirst := .(0)(2)
callFirst [(+ 1)]; //3
```