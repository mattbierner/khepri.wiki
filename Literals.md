Khepri supports the same literals as ECMAScript, with a few important tweaks.

## Number
Whole, fractional, and exponential number literals are supported. However, decimal number literals must always have digits both before and after the decimal place.  ECMAScript hex literals are also supported. 

```
3;
3.14;
65e10;
563.14e-7;
0xa4B4c;
```

## String
Same as ECMAScript, both single and double quoted strings are supported.

## Boolean
Same as ECMAScript.

```
false;
true;
```

## Null
Same as ECMAScript.

```
null;
```

## Regular Expressions
Regular expressions literals are supported but are delineated by back tick `\`` instead of `/`. Regular expressions may also include flags (the characters directly after a regular expression will always be lexed as flags of that regular expression)

```
`^[ \t\r\n]*(ab+)$`;
`[ \t\r\n]`gi
```

## Arrays
Same as ECMAScript but the array literal may not include empty elements or a trailing comma.


```
[0, 1, 2];
[[4], 3];
```

## Objects
Same general syntax ECMAScript with a few important restrictions. Keys must be string literals (either single or double quoted). Also, object literal getters and setters are not supported. If you really need getters and setters, use `Object.defineProperty` instead. Finally, object literals may not include a trailing comma.

```
{'a': 4, '5':{' ': 6}};
```