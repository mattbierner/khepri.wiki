# What Can be Inlined
Khepri may attempt to inline function calls and function currying. Khepri inlining is rather conservative, and this page describes the rules used for inlining. 

### Immutable Declarations and Binding 
Only values bound in simple, immutable bindings may be inlined. Mutable values, such as regular variables declarations, may not be inlined unless they are used in the same scope of declaration (Future versions of Khepri may be better at automatically detecting mutable bindings that are never changed).

```
// This can always be inlined
var sqr =: \x -> x * x;
```

```
var sqr = \x -> x * x;
sqr 2; // here we can inline because we know what `sqr` is

// This too can be fully inlined at this point
// because we can inline `cube` and we know what `sqr` is 
var cube := \x -> sqr(x) * x;
cube 3;

// But if we do some evil mutation
sqr = null;

// We can't inline sqr anymore
cube 3; // outputs: sqr(3) * 3;
```

### Lambda Functions
Only lambda functions may be inlined. Lambda functions have the following properties:

* Expression body. Functions with block bodies cannot be inlined.
* Does not use a [fat arrow unpack](function#fat-arrows-this-unpacks).


## Rules for Inlining a Function Call
A function call (including those that use pipe), may be expanded inline to the function body when the following conditions are met:

* The callee is a lambda function or a constant binding to a lambda function. Callees that are let expression with lambda function bodies may also be inlined.

```
// Since this is a lambda we can inline here.
(\x -> x * x) 2;

var sqr =: \x -> x * x;

// And here too since sqr is an immutable binding to a lambda.
sqr 2;
```

### Arguments Object
Calls to functions that use the arguments object can be inlined, but the arguments object will be a Javascript array of values. Code should only use number index member lookups on the arguments object, and should never depend on arguments object replacement behavior.

```
var args =: \-args(...)-> args;

// This call can be inlined and will always behave correctly
var a =: args(1, 2, 3);
[].prototype.forEach.call(a, console.log);
```

```
var args =: \-args(...)-> args;

// This may work correctly if the function is inlined,
// but not for regular calls.
var a =: args(1, 2, 3);
a.forEach(console.log);
```

### Evaluation
When a function is inlined, the arguments to the inlined function will be evaluated at most once, left to right, before the body of the function is evaluated. 

```
var dup := \x -> [x, x];

// Simple case
dup 3; // [3, 3]


// But when an argument may have side effects
dup Math.random();

// This expands to:
let __t = Math.random() in [__t, __t];
```

During inlining, the compiler may also choose to discard unused arguments.

```
var second := \_ y -> y;

// Since the first arg is unused, `alert 'first'` is never evaluated
second (alert 'first', alert 'second');
```

If the arguments object had been used, then `alert 'first'` would have also been evaluated. Code that depends on all arguments being evaluated should either use a block body or use an arguments unpack in the parameters list. 

### Recursion
Recursive functions can be inlined up a set depth (currently set to 4)

```
var mod10 := \x -> ? x < 10 : x : mod10 (x -10);


mod10 14;
// Outputs
4;

mod10 114
// Outputs
mod10(74);
```

## Currying restrictions
Khepri can also inline certain curry expressions. Most of the same restrictions as inlining a call are enforced.

* The target of the curry expression must be either a lambda function, another curry expression, or a binding to a lambda.
* Additionally, the target of the curry must not use the argument unpack.

```
// Input
with
    x = \a b c -> [a, b, c]
in {
    x @1;
    x @ 1 @ 2;
    x @ 1 @ 2 @ 3 @ alert 'this is not evaluated';
}
```

```
// Output
var x = (function(a, b, c) {
    return [a, b, c];
});
(function(b, c) {
    return [1, b, c];
});
(function(c) {
    return [1, 2, c];
});
(function() {
    return [1, 2, 3];
});
```

### Evaluation
Curry inlining uses the same evaluation rules as call inlining.