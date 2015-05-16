Other optimizations besides [inlining](inlining).

## Constant Propagation

Khepri will attempt to propagate constants though expressions, and reduce simple expressions:

```
// Input from http://en.wikipedia.org/wiki/Constant_propagation
var a = 30;
var b = 9 - (a / 5);
var c;
 
c = b * 4;
if (c > 10)
     c = c - 10;
return c * (60 / a);
```

```
// Output
return 4;
```

Constant propagation works best with immutable bindings, but the value of a mutable binding can be propagated in many cases as well.

## Expression Reduction

As demonstrated by the constant propagation example, the Khepri compiler can also reduce some simple statements. The following reductions are implemented.

* If statement or conditional expression with constant test.
* Unary expression with constant argument.
* Binary expression with two constant arguments.
* Indexing into a constant array or string with a number property.


An constant expression:

* Is composed only of primitives (string, number, boolean) or values that constant propagation and reduction can make primitives.

## Binding Reachability
In order to generate more efficient output, the Khepri compiler can automatically prune any bindings that are never used. This is enabled with the `--prune` compiler flag.

```
// Input
let x = [], y = 2, z = x.(y) in x;

// Prunes both y and z. Output (before constant prop):
let x = [] in x;
```

Assignment expressions are not counted in reachability checks.

```
// Input
var x = 0;
x = 1;
x = x + 3;
var y = 0;
x = y + 1;
y;
```
```
// Output (before constant prop), prunes x
var y = 0;
y;
```