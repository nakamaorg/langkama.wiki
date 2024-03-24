LangKama provides a flexible and intuitive approach to variable management, allowing for the declaration, assignment, and reassignment of variables. This section details the syntax for working with variables in LangKama and describes common error scenarios.

## Variable Declaration and Assignment

### Declaration Without Value
Variables in LangKama can be declared without an initial value. By default, such variables are assigned `bruh` (null).

```php
hear me out var.
```

### Declaration With Value
Variables can also be declared with an initial value. The syntax `hear me out` is used for declaration, followed by the variable name, the `is` keyword, and the value.

```php
hear me out var is 123.
```

## Reassignment
Variables in LangKama can be reassigned to new values after their initial declaration.

```php
hear me out name is "Lang".
name is "Kama".
```

## Error Handling

LangKama includes error handling for various scenarios related to variable management.

### MissingIdentifierError

This error occurs when a variable declaration is missing an identifier.

```php
hear me out.  bs Missing variable name
```

### MissingEqualsError

Triggered when the declaration syntax is incomplete, specifically if the declaration lacks the assignment part.

```php
hear me out var.  bs Missing 'is' and value
```

### IncompleteExpressionError

Occurs when an assignment or reassignment statement is incomplete.

```php
hear me out var is.  bs Missing value after "is"
```

### VariableDefinedError

This error is raised when attempting to declare a variable that has already been declared.

```php
hear me out myVar is 1.
hear me out myVar is 2.  bs Attempting to redeclare "myVar"
```

### VariableNotDefinedError

Occurs when trying to use a variable that has not been declared.

```php
myVar.  bs "myVar" has not been declared
```