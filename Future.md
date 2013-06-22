Ideas and thoughts on future features.

# Restrict Assignment Expressions
Assignment is generally bad and allowing arbitrary assignments in expressions can make code difficult to reason about. However, without fundamental changes to the entire language, we need assignment. Therefore, assignment expressions should be restricted to top level statements and disallowed in primary expressions. This is how assignment is used 99% of the time, so such a change should effect fairly little code.

For implementation, making assignment a statement may be the way to go, as it will be restricted correctly. Translation to ECMAScript would also be trivial.

### TODO
* Are there any cases where existing behavior cannot be replicated using only top level assignments? Usually, fancy use of assignment is just a LOC optimization.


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

