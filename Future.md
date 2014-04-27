Ideas and thoughts on future features.

# Case Expression
As a generalization of Functions, let expressions, and the conditional expression.

```
|- PATTERN_LIST -| GUARD -> BODY

|- PATTERN_LIST =self-| GUARD -> BODY
```

Where:
* `PATTERN_LIST` is zero or more unpacks, such as are found in a function expression.
* `GUARD` is an optional expression evaluated after the pattern list bindings that determines if the body should be run.
* `BODY` is an expression run when GUARD evaluates to true.

Output is a function.

Forms:
```
|- PATTERN_LIST -| GUARD -> BODY
|- PATTERN_LIST -> BODY
|--| GUARD -> BODY
```

Chaining:

```
var fib := 
    |- x -| x < 2 -> x
    |- x          -> fib(x - 1) + fib(x - 2);
```


# Do Expression

```
do (parse)
   x <- string(‘abc’),
   y <- string(‘xyz’)
in
   yield x + y;

parse.bind(string(‘abc’), function(x) {
	return parse.bind(string(‘xyz’), function(y) {
              return parse.just(x + y);
        });
});
```

```
do
   x <- string(‘abc’),
   y <- string(‘xyz’)
in
   x + y;


string(‘abc’).bind(function(x) {
	return string(‘xyz’).bind(function(y) {
              return x + y; // assumed to be something valid
        });
});
```

# Match expression
Add expression to test a value against a set of patterns. More powerful than switch case and it can be used as an expression. A poor current alternative is using object literal:

    // Current solution matching only on string keys, no default values
    var f = \x -> { 'a': 3, 'b': 5 }[x.type];
     
    // hypothetical syntax
    var f = \x -> match (x.type) { 'a': 3, 'b': 5, default: 4 };

The expected behavior when no match is found is not clear, perhaps reduce to undefined? Fallthough would not be allowed.

    var fib = \x -> match (x) { 0: 0, 1: 1, default: fib(x - 1) + fib(x - 2) };

Matches as functions. Regular functions could be expressed as a match with 1 case:

    var fib = match {
        0 -> 0,
        1 -> 1,
        \x -> fib(x - 1) + fib(x - 2) // capture x from first element of argument list
    };

# Better support for variadic functions
Javascript supports variadic functions using the magic 'arguments'
variable, but they are generally annoying to work with. Khepri can make
writing and understanding variadic functions easier.

A new punctuator , "..." the variadic pattern, is introduced for a parameter
representing a variable number of arguments in a function signature. Variadic
functions are just plain old functions with special internal behavior to handle
variadic parameters.

Varadic parameters can be either bound or unbound. Unbound varadic pattern parameters
cannot be accessed in the function but effect the rest of the signature. They
are also useful for documenting intent in the function signature.
Bound can be accessed as an zero or larger array of values. The behavior of 
the 'arguments' variable remains unchanged.

Only one variadic parameter may be used per function. Variadic parameters always
capture as much as possible.

    // Simple bound
    // Sum arguments
    var sum = (first, ...rest) ->
        (rest.length ?
            first :
            first + last.apply(undefined, rest));
    var sum = function(first /*, ...*/) {
        return (arguments.length === 1 ?
            first :
            first + sum.apply(undefined, [].slice.call(arguments, 1)))
    };
    
    // Simple unbound
    // Return last argument
    var last = (..., x) -> x;
    var last = function(/*...*/) {
        return arguments[arguments.length - 1];
    };

Functions with variadic parameters expect arguments for all non variadic
parameters. Not supplying a non variadic parameter behaves the same as not
supplying a regular parameter for a normal function.

    // Unbound with leading arguments
    // Sums the two ends of the array.
    // Here two or more arguments, for x and y, are expected.
    var sumEnds = (first, ..., last) -> first + last;
    var sumEnds = function(first /*, ...*/) {
        return first + arguments[1 + (arguments.length - 2 > 0 ? arguments.length - 2 : 0)];
    };
    
    sumEnds(1, 2, 3); // 4
    sumEnds(1, 2, 3, 4, 5); // 6
    sumEnds(1, 2); // 3
    sumEnds(1); NaN since 1 + undefined === NaN

Any arguments after the variadic parameter are taken as offsets from the end of
the argument list. They however, may never overlap with arguments before, so the
base case simply has the variadic parameter removed.