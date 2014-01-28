# Operators and Symbols



# Precedence
Operator Precedence from lowest to highest:

1. `=` - nonassociative
2. `delete` - nonassociative
3. `,` - left
4. `:` - left
5. `let in` - let body, `\ ->` - function body - right  
6. `? : :` - conditional expression - left
7. `||` - left
8. `&&` - left
9. `|>` - left, `<|` - right
10. `\>`, `\>>` - left, `<\`, `<<\` - right
11. `|` - left
12. `^` - left 
13. `&` - left
14. `==`, `!=`, `===`, `!==` - left
15. `<`, `>`, `<=`, `>=`, `instanceof` - left
16. `<<`, `>>`, `<<<` - left
17. `+`, `-` - left
18. `*`, `/`, `%` - left
19. `!`, `~`, `++`, `--` - right
20. `f x`, `f(x)` - function application - left
21. `@` - left
22. `new` - left
23. `x.z`, `x.(z)` - right
24. `(1 + 2)` - grouping - nonassociative