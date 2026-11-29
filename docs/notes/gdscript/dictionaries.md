# Dictionaries

Dictionaries are a datatype which associates values with keys, whose type can differ.

## Definition

A dictionary is constructed like this:

```gd
Dictionary()
{}
```

They can be written in 2 distinct ways. The Javascript way, or the Lua way:

```gd
# Javascript. Keys can be anything.
var dict: Dictionary[Variant, int] = {
  "a": 1,
  "b": 2,
  2: {
    "d": 3
  },
}

# Lua-like declaration. Keys must be string.
var dict: Dictionary[String, int] = {
  a = 1,
  b = 2,
  # Setting 2 as key doesn't work here as it awaits string-like keys
}
```

!!! warning "Lua-like declaration"
	The Lua-style declaration **only works** if all the keys are simple strings. If it is not the case, then the syntax won't work, and you'll have to switch to the javascript-like syntax.

## Access

Accessing a key can be done as usual. However accessing a key that does not exist results in a runtime error. Consider using the following check before indexing anything:

```gd
dict.has("a") # true
dict.has(1) # false

# Equivalent to
"a" in dict # true
1 in dict # false

dict.get(key) # null safe. The 2d param is the default value to return in case of nonexistence
```

Indexing can be done with lua-style accesses:

```gd
dict["a"]
dict[2]
dict.b # lua-style access
```

And you can assign using the same syntax. Assigning does not require the key to exist by default, and doesn't require any resizing of some sort.

Fetching:

```gd
dict.has(key) or (key in dict)
dict.find_key()
```

## Insertions

The key can be nonexistant at first.

```
dict[key] = value
```

## Size

We can get the number of entries in a dictionary by using `size()`:

```gd
dict.size()
```

We can fetch the array of keys with:

```gd
dict.keys() # ["a", "b", 2]
```

Also the array of values with:

```gd
dict.values() # [1, 2, {d = 3}]
```

## Erasing

Deleting a key is done via `erase`:

```gd
dict.erase(key)
```