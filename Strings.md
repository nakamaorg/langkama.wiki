LangKama supports string data types and provides functionality for string manipulation, including concatenation. This section describes how to declare strings, and perform string concatenation, and addresses common error scenarios related to string operations.

## Declaration

In LangKama, strings are declared by enclosing the text within double quotes `"`. Strings can include any character, including spaces.

### Example

```php
"John"       bs A simple string containing "John"
"John Doe"   bs A string containing a name with a space
```

## Concatenation

LangKama allows string concatenation using the `+` operator. This enables the combination of multiple strings into a single string.

### Example

```php
"John" + " " + "Doe"  bs Results in "John Doe"
```

This operation can be used to dynamically construct strings by combining string literals and string variables.

## Error Handling in String Operations

LangKama includes error handling for string operations to ensure type safety and completeness of expressions.

### IncompleteExpressionError
This error occurs when a string operation is incomplete, such as when the concatenation operator is used without a second operand.

```php
"John" +  bs Incomplete operation, will trigger an error
```

### UnmatchingTypesError
LangKama enforces type consistency in operations. When attempting to concatenate a string with a non-string type (e.g., a number), LangKama will raise an error.

```php
"John" + 1  bs Attempts to concatenate a string with a number, resulting in an error

```