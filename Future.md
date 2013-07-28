Ideas and thoughts on future features.

# With Pipelining
Inspired by F#, repurpose the with keyword to be an operator used for function chaining. 

    var sqrsGt10 = with (stream.map, \x -> x * x) with (stream.filter, \x -> (x > 10));
    [1, 2, 3, 4, 5] with (stream.from) with (sqrsGt10) with (stream.toArray); // [16, 25]
    
    // Is equivalent to:
    var sqrsGt10 = \s -> stream.filter(\x -> (x > 10), stream.map(\x -> x * x, s));
    stream.toArray(sqrsGt10(stream.from([1, 2, 3, 4, 5])));

Translations:

    with (f); // \x -> f(x);
    3 with (f); // (\x -> f(x))(3) // f(3)
    with (f) with (g); // (\x -> (\y -> g(y))(f(x))) // \x -> g(f(x))
    3 with (f) with (g); // (\x -> (\y -> g(y))(f(x)))(3) // g(f(3))
    
    with (f, 10); // \x -> f(10, x);
    3 with (f, 10); // (\x -> f(10, x))(3);

This shows two use cases: direct application where the result is evaluated immediately and the creation of new 
composed functions. With should also support automatic currying of parameters for convince as only a single arg can be threaded through functions.

### Other Considerations

Eliminating the parenthesis would be nice but could introduce language ambiguities:
    
    // Ambiguous bad example
    [3 with f, 29]
    // Is this
    [(3 with f, 29)]
    // or
    [(3 with f), 29]

The syntax `3 with f(29)` was also considered by seems inconsistent with the rest of the language, especially if the with operator is used on the result of a function: `with (f(10, 3), 10)`.

# Eliminating semicolons
Automatic semicolon insertion is bad, but explicitly using semicolons is also not great. Ideally, semicolons can be eliminated while retaining Khepri's use of whitespace. New syntax for statements with optional values, like return, would be required;

# Eliminating commas
This would hard as the ECMASscript grammar is ambiguous without them. Just as an exampleL

    var f = \x y -> x[0] + y[0];
    f([1 2 3] [1]); // what is meant here? Call f with one argument, 2, or call it with two array arguments?

Similar problems exist with numbers, expressions, and objects. Eliminating them just from parameter lists would be easy but make the language more inconsistent. Overall, the benefit is not clear as commas do make intent clear can also make code easier to read.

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


# Modules
Modules can be emulated in Javascript with a number of APIs, including AMD and CommonJs, but adding language level support for modules would be beneficial. The compiled code can then be targeted to a specific Javascript implementation.

## Module Definition
Inspiration is drawn from python and Haskell. A module consists of an optional name and a list of exported values:

    module MODULE_NAME [EXPORTED_SYMBOL_LIST]
    {
        BODY
    }

The list of exported values contains the symbols that the module provides. Checks would ensure these symbols are exported. Inside the body, the exported symbols can be directly assigned but at scoped to the module. An example:

    module math.simple [add, sub]
    {
        add = \a, b -> a + b;
        sub = \a, b -> a - b;
    }

Allowing only one module per file with no nested definitions is a good starting point and would keep translation to the underlying module provider simple. In this case, the name would not really have much use.

## Import

    import MODULE_NAME; // import everything into this namespace
    import MODULE_NAME = ALIAS; // import everything into an alias object
    import MODULE_NAME [SYMBOL1, ...]; // import select symbols into this namespace
    import MODULE_NAME [SYMBOL1, ...] = ALIAS; // import select symbols into an alias object
    import MODULE_NAME [SYMBOL1 = SYMBOL_ALIAS, ...]; // import select symbols, potentially with new names

Usage of example module:
    import math.simple;
    var result = add(3, sub(4, 7));

    import math.simple = math;
    var result = math.add(3, math.sub(4, 7));

    import math.simple [add];
    var result = add(3, 7); // can't use 'sub' here.

    import math.simple [add] = math;
    var result = math.add(3, 7); // can't use 'sub' here.

    import math.simple [add = addition, sub];
    var result = addition(3, sub(7, 9));

    import math.simple [add = addition, sub] = math;
    var result = math.addition(3, math.sub(7, 9));