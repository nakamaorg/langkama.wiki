LangKama supports the creation and use of functions, enabling the encapsulation and reuse of code blocks. Functions in LangKama can take parameters, perform operations, and return results. This section describes how to define and invoke functions in LangKama.

## Function Definition

To define a function in LangKama, use the `let me cook` keyword, followed by the function name and its parameters enclosed in parentheses. The function body is enclosed in curly braces `{}`. A function can return a value using the `reda` keyword. Because Reda™ has to take credit somehow.

```php
let me cook add(a, b) {
  reda a + b;
}
```

This defines a function named `add` that takes two parameters, a and b, and returns their sum.

## Invoking Functions
To invoke a function, simply call it by its name followed by the arguments enclosed in parentheses.

```php
add(1, 2);
```

This calls the `add` function with arguments `1` and `2`, and the function returns the sum `3`.