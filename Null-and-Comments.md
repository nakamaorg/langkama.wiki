LangKama supports null values with the `bruh` identifier and offers a unique syntax for comments, catering to its distinctive, humorous approach. This section explains how to work with null values and how to add comments to your LangKama code.

## Bruh (null)

In LangKama, you can declare variables without initializing them, and by default, they are set to null. This feature allows for the declaration of variables whose values are intended to be set later in the code.

### Example:
```php
hear me out myVar1.
hear me out myVar2 is bruh.
```

When a variable is declared but not assigned any value, LangKama automatically assigns a null value to it. This behavior ensures that variables are always in a defined state, preventing reference errors commonly seen in other programming languages.

## Comments

LangKama adopts a unique approach to comments, using the abbreviation `bs` (for "bullshit") instead of the traditional slashes `//` found in many other programming languages. This choice aligns with the language's playful and unconventional nature.

To add a single-line comment in LangKama, prepend your comment with `bs`. The LangKama interpreter ignores anything that follows `bs` on the same line, allowing you to include notes or disable code temporarily.

### Example

```php
bs This is a single-line comment in LangKama
bs The following line of code is commented out and will not execute
bs reda unusedVariable is 10.
```

### But what about multi-line comments?

If you're serious enough about writing something that requires documentation and conventional code commenting then you are definitely using the wrong language.