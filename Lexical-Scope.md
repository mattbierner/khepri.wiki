Javascript's scoping rules are inconsistent with its C inspired syntax. Some
programmers advocate making this inconsistency clear by explicitly declaring
variables at the start of their scope. Another issue is Javascript's handling of
globals and undeclared variables.

Khepri introduces static checks that enforce lexical scoping based on blocks
and functions. Further checks also enforce that all variables are declared 
before use and that global variables are explicitly listed before use. Khepri
also disallows symbol redefinition. The concept of an immutable binding is
added for values that cannot be directly assigned. All bindings except those
from variable declarations are immutable.

Three elements introduce new a new scope: the program, the function body, and
the block statement. Variables are only valid inside the scope in which they are declared
as well as any enclosed scopes. A variable with the same name as one in an
outer scope hides the outer bindings.

    // Annotated to show which variables are in scope
    // a, b
    var a = 10;
    var b;
    if (a > 0)
    { // a, b, g, f
        var g = 100;
        var f -> \a -> { var z = 13; return a - g; } // a, b, g, f, a, z
        b = f(3);
    }

Variables declarations are evaluated in order, and only previously declared
variables can be used. This is a restriction of Javascript where declarations are
evaluated first and variables bound to undefined before statements
are evaluated:

    var h = "hello";
    var message = h + " " + w; // error, w used before declared.
    var w = "world";

Implicit blocks also introduce a new scope, such as if or for statements without
brackets:

    var h = "hello";
    if (h)
        var w = "world";
    var message = h + " " + w; // error, w used outside of implicit if block.

Duplicate variables in the same scope are disallowed:

    var b = 3;
    var c = b;
    var b = c; // Error, b already declared.

Similarly, duplicate parameter names and let bindings in the same scope are disallowed:

    \x, y, x -> x + y; // error, x defined twice.
    
    let x = 3, y = x + 10, x = y - 3 in x; // error, x defined twice.

Only variables from variable declarations has mutable bindings, meaning they can
be reassigned. Those from static declarations, catch clauses, function parameters,
and let bindings are immutable cannot be reassigned.

    var a = 4;
    a = 10; // ok;
    
    static g;
    g = 323; // Error, g is immutable
    
    var f = \x -> { var x = 3; return x + 1; }; // error, x is immutable in scope
    var f = \x -> { { var x = 3; return x + 1; } }; // ok, new scope 

Globals can used by declaring them with the 'static' keyword. 'static' is
already a reserved work in ECMAScript 5.1. By default, builtin object globals
are already declared, but this does not include any DOM objects.
'static' only suppresses checks on the global variables, it does not effect the 
behavior of the program. 

    static define; // tell the interpreter to expect a global called 'define'
    define([], function() {
        var props = {'x': {'value': 3}};
        return Object.keys({}, props); // 'Object' builtin ok even without explicit static.
    });

Use of a global can also be restricted to a block. This may help make intent
clearer but does not change the meaning of the actual program

    var a = \x -> {
        static $;
        return $('<div></div>');
