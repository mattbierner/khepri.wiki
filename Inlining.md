# What Can be Inlined

### Declarations
Only values bound in simple, immutable bindings may be inlined. Values bound by a mutable variable declarations may not be inlined.

```
// This can be inlined
var sqr := \x -> x * x;

// This cannot be since the binding of `sqr` could change.
var sqr = \x -> x * x;
```

Additionally, only simple `ID = VALUE` bindings can be inlined.

```
// This can be inlined
let sqr := \x -> x * x in sqr 3;

// This cannot be since the `sqr` binding is complex
let sqr#{length} := \x -> x * x in sqr 3;
```

### Functions
Only lambda functions may be inlined. A lambda functions has the following properties:

* Expression body. Functions with block bodies cannot be inlined.
* Does not use a fat arrow unpack.
* Does not use the arguments unpack. (This may be relaxed in the future)


## Inlining rules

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



