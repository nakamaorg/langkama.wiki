LangKama supports basic arithmetic operations and follows conventional precedence rules to ensure intuitive mathematical expressions. This section outlines the supported operations and how to handle potential errors.

## Supported Operations
LangKama supports the following arithmetic operations:

* **Addition (+)**: Adds two numbers.
* **Subtraction (-)**: Subtracts the second number from the first.
* **Multiplication (*)**: Multiplies two numbers.
* **Division (/)**: Divides the first number by the second. Division by zero will result in an error.
* **Modulo (%)**: Returns the remainder of the division of the first number by the second.

Examples:

```php
1 + 2   bs Addition, result: 3
1 - 2   bs Subtraction, result: -1
2 * 4   bs Multiplication, result: 8
3 / 2   bs Division, result: 1.5
8 % 2   bs Modulo, result: 0

```

## Precedence and Grouping

LangKama follows the standard arithmetic precedence rules:

Parentheses (()) for explicit grouping
Multiplication and division
Addition and subtraction