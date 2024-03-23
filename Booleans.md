LangKama supports Boolean values and logic operations, enabling decision-making and control flow within programs. This section details the handling of Boolean values, the use of equality and logical operators, and the unique syntax for declarations and operations in LangKama.

LangKama denotes truthy and falsy values with unique identifiers:

* **Truthy value**: Represented by `W`.
* **Falsy value**: Represented by `L`.

### Example

```php
reda W;  bs Assigns a truthy value
reda L;  bs Assigns a falsy value
```

## Equality Operator `=`

LangKama uses the equality operator to compare values, returning a Boolean result.

### Example

```php
a sa7 hear me out a is 1;
a sa7 hear me out b is 2;

reda a = b;  bs Checks if "a" is equal to "b", result: false
```

## Logical NOT Operator `!`

The logical NOT operator inverts the Boolean value of its operand.

### Example

```php
reda !W;  bs Inverts truthy value, result: false
reda !L;  bs Inverts falsy value, result: true
```

## Logical AND Operator `&`

This operator returns true if both operands are true, otherwise returns false.

### Example

```php
reda L & W;  bs Falsy AND truthy, result: false
reda W & W;  bs Truthy AND truthy, result: true
```

## Logical OR Operator `|`

The OR operator returns true if at least one of the operands is true.

### Example

```php
reda L | W;  bs Falsy OR truthy, result: true
reda L | L;  bs Falsy OR falsy, result: false
```