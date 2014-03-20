Most Khepri operators can be converted to functions by wrapping them in parentheses:

```
var add = (+);
add(1, 2); // 3
```

This allows operators to be passed directly to functions:

```
[1, 2, 3].reduce((+), 0); // 6
```

## Currying
As shorthand for curing an operator, you can including curried arguments in the parentheses.

```
var add10 = (+, 10);
add10(2); // 12
```

Currying always curries the first arguments of the operator.

## Operators
The following operators can be converted.

Note that logical operator, like regular functions, do not use short-circuit evaluation once they are converted to functions.

### Unary
* `typeof`
* `void`
* `~`
* `!`
* `++`
* `--`

### Binary
* `instanceof`
* `*`
* `/`
* `+`
* `-`
* `%`
* `<<`
* `>>`
* `>>>`
* `<`
* `>`
* `<=`
* `>=`
* `==`
* `===`
* `!=`
* `!==`
* `&&`
* `||`
* `|>`
* `<|`
* `\>`
* `\>>`
* `<\`
* `<<\`
* `.` - Computed member

### Ternary
* `?`