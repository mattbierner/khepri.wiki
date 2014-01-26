Khepri modifies the ECMASscript `with` statement to behave like a statement level [let expression](let-expression).

```
with x = 10, y = 5 in { 
    if (x > y)
        reutrn x;
    return y;
}
```

Unlike the `let` statement, `with` statements can contain any flow control statements like `return`, `throw`, `break`, and `continue`. The body of a with statement must be a statement block. 

### Scope and Bindings
With statements bindings may use any [unpack](unpack-patterns) use the same rules as [let expressions](let-expression). All bindings are immutable and only valid inside of the body.


## Import Pattern
With statements bindings also allow a special syntax for importing a [package](packages)

```
with
    import 'lib/math' math#{min max},
    import 'lib/str' {match search}
{
     return math.min(math.max(10, 4), 5);
}
````

The import pattern takes a string package name and any [unpack](unpack-patterns). It tries to load the given package and unpacks its value.