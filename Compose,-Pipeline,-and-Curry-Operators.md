## Function Currying
Parenthesized comma separated expressions curry functions. 

```
var add = \x y -> x + y;
    
var add10 = (add, 10);
add10(3); // 13
add10("abc"); "10abc";
```

The `this` binding of a function cannot be changed using the curry operator. Use `Function.prototype.bind` for this.

Subexpressions can still be grouped using parentheses without any arguments:

```
5 * (1 + 3) / 2;
```

### Evaluation and Checks
Both the target function and the curried arguments are evaluated once when the curry expression is encountered. 

No type checks are performed so it is possible to curry non functions, resulting in a runtime error:

```
(null, 2); // errors since null is not callable.
```

### Currying and Converting Operators
Select unary, binary, and ternary operators can also be converted to regular functions using curry syntax:

```
var binary = \op x y -> op(x, y);
    
var add = (binary, (+)); // passing + as a function
add(2, 5); // 7
```

Logical and conditional expressions may be converted but the converted form will eagerly evaluate all arguments like normal functions do.

```
var args = \args(...) -> args;
var foldl = \f z x -> Array.prototype.reduce.call(x, f, z);

// Function that sums its arguments
var add = args \> (foldl, (+), 0);
add(); // 0;
add(3); // 3
add(3, 10, 5); // 18
```

## Forward Composition Operator
The `\>` and `\>>` operators composes two functions into a new function. Using the `\>` operator, the resulting function takes a single argument while the result of the `\>>` takes an arbitrary number of arguments.

```
// pseudo code for operators
var (\>) = \a, b -> \x -> b(a(x));
var (\>>) = \a, b -> \args(...) -> b(a.apply(null, args));
```

The compose function is like F#'s `>>` operator but the reverse of Haskell's `.`.

### Associativity and Precedence
The composition operators are left associative and have the lowest lower precedence. Both `\>` and `\>>` have the same precedence, and also have the same precedence as the reverse composition operators.
They have higher precedence than the pipe operator.

```
var f = \x -> x + 10,
    g = \x -> x / 2;

(g \> f)(4); // 12
(f \> g)(4); // 7
(g \> g \> f)(4); // (g \> (g \> f))(4) // 11
(g \> f \> f)(4); // 22
```

## Reverse Composition Operator
The `<\` and `<<\` operators behave the same as the corresponding regular
composition operators with their arguments flipped:

var (<\) = \f, g -> \x -> f(g(x));

var (<\) = \g, g -> \args(...) -> f(g.apply(null, args));

### Associativity and Precedence
The reverse compose operators are right associative and have the same precedence as the forward compose operators:

```
var f = \x -> x + 10,
    g = \x -> x / 2;

(f <\ g)(10); // 15

(f <\ f <\ g)(10); // (f <\ (f <\ g))(10); // 25

(f <\ g \> f)(10); // ((f <\ g) \> f)(10); // 25

(f \> g <\ f)(10); // ((f \> g) <\ f)(10); // g(f(f(10))) // 15
```

## Pipe Operator
The `|>` operator applies a function on the right to input on the left.

```
// pseudo-code
var (|>) = \x, f -> f(x);
```

The `|>` is left associative and has lower precedence than the conditional and
compose expressions.

The pipe operator is useful for chaining multiple functions together in a more
readable way.

```
var f = \x -> x + 10,
    g = \x -> x / 2;

// Basic
10 |> g; // 5

// Lower precedence than other binary ops
6 + 10 |> g; // (6 + 10) |> g; // 8

// Left associative
10 |> f |> g; // (10 |> f) |> g; // 10

// Lower precedence than compose
10 |> g \> f; // 10 |> (g \> f) // 15

// Higher precedence than logical ops
(0 |> g) ? 10 |> f : 5 |> f // (0 |> g) ? (10 |> f) : (5 |> f); // 15
```

## Reverse Pipe Operator
The `<|` operator behaves the same as the pipe operator with its arguments flipped:

```
// pseudo-code
var (<|) = \f, x -> f(x);
```

This is the same as a normal function call, but the reverse pipe operator allows the parenthesis to be removed, which may make code clearer

The reverse pipe is right associative and has equal precedence as the regular pipe operator:

```
var f = \x -> x + 10,
    g = \x -> x / 2;

g |> 10; // 5

f |> g |> 10; // g |> (g |> 10); // f(g(10)); // 15

f <| 10 |> g; // g(f(10)); // 10
```