# What Can be Inlined
Khepri may attempt to inline function calls and function currying. Khepri inlining is rather conservative, and this page describes the rules used for inlining. 

### Immutable Declarations and Binding 
Only values bound in simple, immutable bindings may be inlined. Values bound by a mutable variable declarations may not be inlined.

```
// This can be inlined
var sqr =: \x -> x * x;

// This cannot be since the binding of `sqr` could change.
var sqr = \x -> x * x;
```

### Lambda Functions
Only lambda functions may be inlined. A lambda functions has the following properties:

* Expression body. Functions with block bodies cannot be inlined.
* Does not use a fat arrow unpack.
* Does not reference itself (May be relaxed in the future).



## Rules for Inlining a Function Call
A function call (including those that use pipe), may be inline expanded to the function body when the following conditions are met:

* The callee is a lambda function or a constant binding to a lambda function.

```
(\x -> x * x) 2;
// Since this is a lambda

```

### Arguments Object
Functions that use the arguments object can be inlined, but the arguments object will be a Javascript array of values. Code should only use number index member lookups on the arguments object, and should not depend on arguments object replacement behavior.

```
// This function can be inlined and will behave correctly
var args =: \args(...) -> args;

var a =: args(1, 2, 3);
[].prototype.forEach.call(a, console.log);


// Resulting code
var args =: \args(...) -> args;
var a =: [1, 2, 3];
[].prototype.forEach.call(a, console.log);
```

```
// This may work correctly if the function is inlined,
// but not for regular calls.
var a =: args(1, 2, 3);
a.forEach(console.log);
```

### Evaluation
When a function is inlined, the arguments to the inlined function will be evaluated at most once, left to right. 

```
var dup := \x -> [x, x];

// Simple case
dup 3; // [3, 3]


// But when an argument may have side effects
dup Math.random();

// This expands to:
let __t = Math.random() in [__t, __t];
```


### Currying restrictions
Additionally, inlining of a curry operator add the restriction that the target function cannot use the arguments unpack.


## Evaluation rules

### Evaluation
When a function is inlined, the arguments to the inlined function will be evaluated at most once, left to right. 

```
var dup := \x -> [x, x];

// Simple case
dup 3; // [3, 3]


// But when an argument may have side effects
dup Math.random();

// This expands to:
let __t = Math.random() in [__t, __t];
```


Inlined functions are free to discard arguments. Discarded arguments are never evaluated.

```
var sink := \_ snd -> snd;
static alert;

// This will only show "second" once and never show "first"
sink (alert "first", alert "second");
```


