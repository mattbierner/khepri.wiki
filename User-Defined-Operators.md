**This page details an upcoming feature not supported the current  Khepri release V0.24.**


Khepri allows programers to create and use custom prefix unary and infix binary operators that behave like normal ECMAScript operators.

## Operation Declaration
In order to support compilation without using a linker, Khepri user defined operators must meet a few conditions.

### Prefix Op
Prefix operators must start with one of: `~`, `~`, `++`, `--` followed by zero or more of any of the following characters: `?:+-*/%|&^<>=!~@`

Prefix ops all have the same precedence.

During lexing and parsing, Khepri will tokenize prefix ops without whitespace separators as compound ops. The compiler splits compound ops by matching the longest available operators:

```
var (!~) = ...;

!!~!!~3;
// Is tokenized to
! !~ ! !~ 3;
```

### Infix Op
An user infix operator must be some builtin Khepri [operator](Symbols-and-Operators) followed by zero or more of any of the following characters: `?:+-*/%|&^<>=!~@`

Infix operators inherit their precedence from the builtin Khepri operator they are prefixed with.


```
// The prefix for this is `+` so it has same precedence as `+`
var (+|+) = Array.prototype.concat.bind [];

// Prefix for this is `<`, same precedence as `<`
var (<*>) = \f x -> Array.prototype.map.call(x, f);

[1, 2, 3] +|+ (*2) <*> [4, 5, 6] +|+ [7, 8, 9];

// Groups To
[1, 2, 3] +|+ ((*2) <*> ([4, 5, 6] +|+ [7, 8, 9]));
```

Unlike prefix ops, the compiler will not group or split ops, including the case where a binary could be split into a binary and unary.

```
// You need a space here or else the compiler thinks you are using a `+?` infix op
1 +!false;
```

## Usage

### Declaration
User defined operators may be defined in a variable declaration, [let expression](let-expression), or [with statement](with-statement). Simply wrap the operator in parens:

```
var (**) := Math.pow;
let (**) = Math.pow in ...;
with (**) = Math.pow in { ... }
```

#### As a Parameter / Subunpack
User defined ops may also appear as function parameter:

```
var do := \(+) -> \a b -> a + b;

var f = do \ x y -> [x, y];
f(1, 2); // [1, 2] 
```

Or the operator maybe part of a binding unpack :

```
let [(+), (-), (*), (/), (%)] = math in ...;
```

### Imports/Exports
Packages can import and export any user defined operator:

```
package (
   (**))
{
   (**) := Math.pow;
}
```

```
package with
     import 'math' {
         (**)}
{
   2 ** 3; // 8
}
```



### Scoping
Operators follow the same lexical scoping rules as identifiers

### Hiding Existing Ops
You can locally hide/overload any builtin ECMAScript operator.

```
var (===) = \x y -> x.eq(y);

a === b && c === d;

// outputs ----
a.eq(b) && c.eq(d);
```

This can also be restricted to local use
```
1 + (let (+) = (-) in 2 + 3 + 4) + 5;

// outputs ----
1 + 2 - 3 - 4 + 5
```

### Operator To Function
You can convert your fancy operators back to functions as you can with any operator:

```
var (**) = Math.pow;

(**)(2, 3); // 8

[1, 2, 3].map(**, 2); // [2, 4, 8]
```

Binary ops can also be flipped and curried:

```
var (**) = Math.pow;

[1, 2, 3].map(_ ** 2); // [1, 4, 9]
```

 