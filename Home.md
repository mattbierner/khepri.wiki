## Language

### Core
* [Literals](literals)
* [Comments and Whitespace](Comments-and-Whitespace)
* [Scope and Bindings](lexical-scope)
  * [Globals](lexical-scope#globals)
  * [Mutable and Immutable bindings](lexical-scope#binding-mutability) 
* [Unpacks](unpack-patterns)
  * [Object and array unpacks](unpack-patterns#array-pattern)
  * [Slice unpacks](unpack-patterns#slice-unpack)
* [Symbols and Operators](Symbols-and-Operators)
  * [Partial Application](Symbols-and-Operators#---partial-application-operator)
  * [Compose](Symbols-and-Operators#-and----forward-composition-operator)
  * [Pipe](Symbols-and-Operators#---pipe-operator)

### Elements
* [Functions](functions) - Lambda syntax
  * [Named functions](functions#named-functions)
  * [Arguments unpack](functions#arguments-pattern) - Unpacking the arguments object
  * [Argument Slices](functions#argument-slices) - Unpacking a variable number of arguments to an array.
  * [Self unpack / Fat arrow](functions#fat-arrows-this-unpacks) - Unpacking the `this` object
* [Let Expression](let-expression) - Binds values in an expression
  * [Unpacks](let-expression#unpacks)
  * [Reclusive bindings](let-expression#recursive-bindings)
* [With Statement](with-statement) - Binds values in a statement
  * [Package imports](with-statement#import-pattern)
* [Packages](packages)
  * [Exports](packages#exports)
  * [Imports](packages#imports)
* [Variable Declarations](variable-declarations)
* [User Defined Operators](User-Defined-Operators) - Defining and using custom prefix and infix ops.
* [Operator To Function](Operator-To-Function) - Converting operators to functions.

### Other
* [Other Differences From ECMAScript](Other-Differences-From-ECMAScript)

## Tools

### Compiler
* [Compiler command line tool](compiler)
  * [Input and Output](compiler#input-and-output)
  * [File watching](compiler#file-watching) - Auto compile changed files
  * [Flags](compiler#flags)
* [Compiler Optimizations](compiler-optimizations)
  * [Inlining](inlining)

### Other Tooling
* [Git pre-commit hook](https://gist.github.com/mattbierner/8529020) to auto compile changed Khepri files before commit.
* Node `package.json` [build scripts example](https://github.com/mattbierner/akh/blob/master/package.json)


## Development