LangKama supports basic arithmetic operations and follows conventional precedence rules to ensure intuitive mathematical expressions. This section outlines the supported operations and how to handle potential errors.

## Supported Operations
LangKama supports the following arithmetic operations:

* **Addition (+)**: Adds two numbers.
* **Subtraction (-)**: Subtracts the second number from the first.
* **Multiplication (*)**: Multiplies two numbers.
* **Division (/)**: Divides the first number by the second. Division by zero will result in an error.
* **Modulo (%)**: Returns the remainder of the division of the first number by the second.

### Examples:

```php
1 + 2   bs Addition, result: 3
1 - 2   bs Subtraction, result: -1
2 * 4   bs Multiplication, result: 8
3 / 2   bs Division, result: 1.5
8 % 2   bs Modulo, result: 0
```

## Precedence and Grouping
LangKama follows the standard arithmetic precedence rules:

1. Parentheses (`()`) for explicit grouping
1. Multiplication and division
1. Addition and subtraction

### Examples:

```php
1 - 2 * 3              bs Result: -5
(1 - 2) * 3            bs Result: -3
(1 - 7 * (1 - 2)) * 3  bs Result: 24
2 - 3 / 3              bs Result: 1
(9 - 3) / 4            bs Result: 1.5
```

Complex expressions are evaluated correctly following these rules.

## Error Handling
LangKama includes error handling for common mistakes in arithmetic expressions:

**IncompleteExpressionError**: Triggered by an incomplete arithm* etic expression.
* **UnmatchingTypesError**: Occurs when attempting arithmetic operations on incompatible types (e.g., adding a number to a string).

```php
1 +              bs Incomplete operation
1 + "2"          bs Arithmetics on different data types
```

In each case, LangKama will generate an appropriate error to help identify and resolve the issue.