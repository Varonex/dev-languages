# String

A string is a chain of text.

## Declaration

- `""` to create a string.
- `&""` to create a `StringName`.
- `^""` to create a `NodePath`.

## Interpretation escape

To avoid escaping each and every char in a string, use the `r` prefix. Thus:

```gd
print("Hi\nI'm Newton")
# Hi
# I'm Newton
```

would become:

```gd
print(r"Hi\nI'm Newton")
# Hi\n I'm\nI'm Newton
```

## Format string & interpolation

Format string is a way to replace markers within a string into values, the same way printf works in C. You achieve it that way:

```gd
# String as lvalue, array as rvalue, "%" as operator
var res: String = "This is my input: \"%s\", written by me, %s!" % ["InputExample", "Varonex"]
# "This is my input: "InputExample", written by me, Varonex!"

# Single markers don't require to use an array as rvalue
res = "A single marker ! My number = %d!" % 10
# A single marker ! My number = 10!
```

A varied list of formats, with specific modifiers, available [here](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_format_string.html#placeholder-types).