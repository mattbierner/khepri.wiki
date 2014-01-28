# Precedence
Precedence of operators from lowest to highest:

1. `=` - nonassociative
2. `delete` - nonassociative
3. `,` - left
4. `:` - left 
5. `||` - left
6. `&&` - left
7. `|>` - left, `<|` - right
8. `\>`, `\>>` - left, `<\`, `<<\` - right
9. `|` - left
10. `^` - left 
11. `&` - left
12. `==`, `!=`, `===`, `!==` - left
13. `<`, `>`, `<=`, `>=`, `instanceof` - left
14. `<<`, `>>`, `<<<` - left
15. `+`, `-` - left
16. `*`, `/`, `%` - left
17. `!`, `~`, `++`, `--` - right
18. `f x` - function application - left
19. `@` - left
20. `new` - left
21. `x.z`, `x.(z)` - right
22. `? : :`, `let`, `\` - left