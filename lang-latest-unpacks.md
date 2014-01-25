Khepri allows writing more concise expressions with a pattern syntax to unpack
values into into multiple identifiers. Patterns may be used in function parameter
lists, let expressions, and with expressions.

Unpack patterns effect the behavior of the generated code and have nothing
to do with pattern matching. All effects happen at runtime.

Comma separators are optional in all patterns.

#### Identifier Pattern
Same as ECMAScript. Binds argument at position to name for function body.

    (\a b c -> [a, b, c])(1, 2); // [1,2,undefined]
    
    (\a, b, c -> [a, b, c])(1, 2); // [1,2,undefined]

#### Ellipsis Pattern
Currently used only for annotation to represent a variable number of arguments.
It should only be used as the last pattern in a parameter list as
future use of Ellipsis may change but will not effect this use.

    var l = \a, ... -> [a, arguments];

#### Array Pattern
Performs a runtime unpacking of a parameter. Identifiers are bound to the unpacked
value of the paramter a the given index. 

    var first = \[x] -> x;
    var first = \arr -> arr[0];
    
    var add = \[x y] -> x + y;
    var add = \[x, y] -> x + y;
   
    var add = \arr -> arr[0] + arr[1];
    
No type checks are performed so it is possible to pass in array like objects or
invalid objects:

    var first = \[x] -> x;
    first("abc"); // a
    first({'0': 10, '1': 2}); // 10
    first(null); // error, accessing null[0]

Patterns can be arbitrarily nested:

    var dot2 = \[[a, b], [x, y]] -> a * x + b * y;
    dot2([[1, 2], [3, 4]]); // 11
    
    //translation
    var dot2 = \arr -> arr[0][0] + arr[1][0] + arr[0][1] + arr[1][1];
    
#### Object Pattern
Object patterns generalize array pattern for use with any string keys. Identifiers
are bound to the unpacked value of the paramter's member given name at runtime.

    var swapAB =  \{'a': a, 'b': b} -> ({'a': b, 'b': a});
    var swapAB =  \obj -> ({'a': obj['b'], 'b': obj['a']});
    swapAB({'a': 3, 'b': 5}); // {'a': 5, 'b': 3};

Object patterns can be nested:

    var nested = \{'c': [x, {'value': y}]} -> x + y;

As shorthand, properties that have names that are valid identifiers can be
unpacked directly by using the identifier as the key to unpack:

    \{x, y}-> x + y;
    
    var swapAB =  \{a, b} -> ({'a': b, 'b': a});

#### As Pattern
The as pattern unpacks a value to an identifier and then unpacks the value again
with another pattern. This is similar to Haskell's `@`. It can be used in any
other pattern.

    var dup = \arr#[x ...] -> [x, arr];
    dup([1, [2]]); //[1, [1, [2]]]; 

Used as a top level in an object pattern, the as pattern specifies the key to unpack:

    var dup = \{x#{y}} -> y;
    
    // is short for;
    var dup = \{'x': {y}} -> y;
    
#### Arguments Pattern
The arguments pattern is used to unpack the arguments object in functions.
Two forms exist, explicit which allows access to the underlying arguments object
and implicit which only allows the individual arguments to be accessed.
The `arguments` magic identifier is no longer valid and this is the only way to
access the arguments.

Implicit form is a list (optionally comma separated) of zero or more patterns. Each pattern
unpacks the argument value at its index.

    var f = \x y {z} -> x + y + z;
    f(1, 3, {'z': 5}); // 9

Explicit form adds an optional unpack for the arguments object itself. It is
an optional identifier pattern followed by a parenthesized comma separated list
of patterns for the individual argument unpacks.

    var f = \args(...) -> args.length;
    f(1, 2); // 2;
    f(1, 2, 3, 4); // 4