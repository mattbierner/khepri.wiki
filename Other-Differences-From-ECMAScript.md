# Modified

## Restrict Assignment and Delete Expressions
Assignment is generally dangerous and allowing arbitrary assignments in expressions can make code difficult to reason about. However, without fundamental changes to the entire language, we need assignment. Therefore, Khepri restricts assignment and deletion to top level statements. 


In a statement, any expression may either be a normal expression or either an assignment or delete expression:

```
var a = {'x': 4};

a.x = 34; // valid since used as statement
a = {}; // also valid
if (a = {}) {} // also valid

b = (a = 4) + 3; // error, assignment used in expression
```

The left hand side of assignment and delete expressions must be either an identifier or a member expression.

```
3 = 4; // error, as lhs not identifier or member expression

delete 3; // Also an error.
```

### Assignment Chaining

Assignment expressions can be chained as long as the LHS of all assignment expressions is an identifier or a member expression.

```
var a, b;
a = b = 4; // this is ok
a.x = b.y = 4; // this too
a = b(1) = 4; // but not this because of the function call `b(1)`
```

## Switch Default Clause
The default clause in a switch statement remains optional, but must be the last clause in the switch statement.

## Object Literal Keys
Like JSON, object literal keys must be strings. ECMAScript normally allows number and identifier key values as well.

## Regular Expression Literal Syntax
Backticks are used to mark the start and the end of regular expressions instead of slashes. This eliminates the need for having two top level elements in the 
grammar.

```
var re = `ab+c`g;
```

## Numeric Literals with Leading Decimals
All numeric literals must begin with a digit. Literals like `.5` that are valid numbers in ECMAScript are not supported.

# Removed

## This expression
Use [fat arrow this unpacks](functions).

## Function Declarations
Function declarations are not necessary. Use [function expressions](functions).

## Object Literal getters and setter syntax
The `get` and `set` syntax in object literals is not supported. Use `Object.defineProperty`.

## Sequence Expressions
Comma separated sequences of expressions are not allowed. An expression must be 
a single expression. The syntax is reused for curry expressions.

## ECMAScript style With Statement
ECMAScript's with statement is not supported. Khepri repurposes the [with statement](with-statement) to behave like a statement level let binding.

## Labeled Statements
Make language more ambiguous.

## Semicolon Insertion and Significant Whitespace
Semicolon insertion is not supported and whitespace is no longer significant.
Real semicolons must always be used.

```
// Khepri will ignore whitespace and not insert semicolons
var z = \x, y -> {
return
        
          x + y;
};
```

### Empty Array Literal Elements
Array literals do not support empty elements or a trailing comma. Use an explicit undefined value.

### Object Literal Trailing Comma
Object literals may not have a trailing comma.

### In Operator
The in operator is not supported, but `in` remains a reserved word and is used by [let expressions](let-expressions).

### For In Statement
Since the `in` operator is not supported, `for-in` statement is also not supported. Other solutions usually exist, such as `forEach`.

### Increment and Decrement Operators
Where mutable state must be used, make it more explicit. 

### Compound Assignment Operators
Where mutable state must be used, make it more explicit. 