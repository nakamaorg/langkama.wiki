LangKama supports array data structures, enabling the storage and manipulation of ordered collections of values. This section details the operations related to arrays, including declaration, indexing, modification, and common array operations like push and pop, as well as the handling of errors associated with arrays.

## Array Declaration

### Declaration with Initial Values
Arrays can be declared with an initial set of values enclosed in brackets `[]`.

```php
a sa7 hear me out arr[] is [1, 2, 3].
```

### Empty Array Declaration
Arrays can also be declared without any initial values, creating an empty array.

```php
hear me out arr[].
```

## Array Indexing and Assignment

### Accessing Array Elements
Elements in an array can be accessed using their index. LangKama uses zero-based indexing.

```php
reda arr[1].  bs Accesses the second element in the array
```

### Modifying Array Elements
Array elements can be modified by assigning a new value to a specific index.

```php
arr[0] is 100.  bs Changes the first element of the array to 100
```

### Array Length
The length of an array can be retrieved using the `length` function.

```php
reda length(arr).
```

### Push and Pop Operations
Elements can be added to the end of an array using the `push` function. The push function returns the new array length.

```php
hear me out arr[].
a sa7 hear me out len is push("arr", 5).  bs Adds "5" to the end of "arr"
```

The `pop` function removes the last element from an array and returns it.

```php
hear me out arr[] is [1, 2, 3).
a sa7 hear me out removedElement is pop("arr").  bs Removes 3 from "arr"
```

## Error Handling

### ExpectedCloseBrackError
This error occurs when there's a missing closing bracket in an array declaration or access.

```php
hear me out arr[ is [].  bs Missing closing bracket
```