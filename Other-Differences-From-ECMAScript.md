
## Removed
### This expression
Use [fat arrow this unpacks](functions).

### Function Declarations
Function declarations are not necessary. Use [function expressions](functions).

### Object Literal getters and setter syntax
The `get` and `set` syntax in object literals is not supported. Use `Object.defineProperty`.

### Sequence Expressions
Comma separated sequences of expressions are not allowed. An expressions must be 
a single expression. The syntax is reused for curry expressions.

### ECMAScript style With Statement
ECMAScript's with statement is not supported. Khepri repurposes the [with statement](with-statement) to behave like a statement level let binding.

### Labeled Statements
Make language more ambiguous.

### Semicolon Insertion and Significant Whitespace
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
The in operator is not supported, but 'in' remains a reserved word and is used in let expressions

### For In Statement
Since the 'in' operator is not supported, for in statements are also not supported. Other solutions usually exist, such as 'forEach'.

### Increment and Decrement Operators
Where mutable state must be used, make it more explicit. 

### Compound Assignment Operators
Where mutable state must be used, make it more explicit. 