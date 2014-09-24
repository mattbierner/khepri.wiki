## Language

### Core
* [Literals](literals)
* [Comments and Whitespace](Comments-and-Whitespace)
* [Scope and Bindings](lexical-scope)
  * [Globals](lexical-scope#globals)
  * [Mutable and Immutable Bindings](lexical-scope#binding-mutability) 
* [Unpacks](unpack-patterns)
  * [Object and Array Unpacks](unpack-patterns#array-pattern)
  * [Slice Unpacks](unpack-patterns#slice-unpack)
  * [Checked Object Unpacks](Unpack-Patterns#checked-object-patterns)
* [Symbols and Operators](Symbols-and-Operators)
  * [Partial Application `@`](Symbols-and-Operators#---partial-application-operator)
  * [Compose `\>` `\>>`](Symbols-and-Operators#-and----forward-composition-operator)
  * [Pipe `<|` `|>` `<<|` `|>>`](Symbols-and-Operators#---pipe-operator)
  * [Check `??`](Symbols-and-Operators#---check-operator)

### Elements
* [Functions](functions) - Lambda syntax
  * [Named Functions](functions#named-functions)
  * [Arguments Unpack](functions#arguments-pattern) - Unpacking the arguments object
  * [Argument Slices](functions#argument-slices) - Unpacking a variable number of arguments to an array.
  * [Self Unpack / Fat Arrow](functions#fat-arrows-this-unpacks) - Unpacking the `this` object
* [Let Expression](let-expression) - Binds values in an expression
  * [Unpacks](let-expression#unpacks)
  * [Reclusive Bindings](let-expression#recursive-bindings)
* [With Statement](with-statement) - Binds values in a statement
  * [Package Imports](with-statement#import-pattern)
* [Packages](packages)
  * [Exports](packages#exports)
  * [Imports](packages#imports)
* [Variable Declarations](variable-declarations)
* [User Defined Operators](User-Defined-Operators) - Defining and using custom prefix and infix ops.
* [Operator To Function](Operator-To-Function) - Converting operators to functions.
* [Dot Expressions](Dot-Expressions)

### Other
* [Other Differences From ECMAScript](Other-Differences-From-ECMAScript)
* [Useful syntax](useful-syntax) - Using Khepri language elements together to build more expressive code. 

## Tools

### Compiler
* [Compiler command line tool](compiler)
  * [Input and Output](compiler#input-and-output)
  * [File watching](compiler#file-watching) - Auto compile changed files
  * [Flags](compiler#flags)
  * [Why is the Compiler So Damn Slow?](compiler#why-is-the-compiler-so-damn-slow)
* [Compiler Optimizations](compiler-optimizations)
  * [Inlining](inlining)

### Other Tooling
* [Git pre-commit hook](https://gist.github.com/mattbierner/8529020) to auto compile changed Khepri files before commit.
* Node `package.json` [build scripts example](https://github.com/mattbierner/akh/blob/master/package.json)


## Development