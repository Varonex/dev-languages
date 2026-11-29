# Match (aka Switch)

Matches help in having a quicker workflow. They're an equivalent to switch statements. Unlike traditional switches, no need to break, as the fall-through mechanism isn't implemented. However, it remains a topdown execution. The order of declaration is of course important.

## Simple matching

A match bases itself on a single value:

```gd
var x: int = 2

match x:
	1: print("x == 1")
	2: print("x == 2") # Will fall in here and exits
	_: pass # Wildcard (aka default)
```

## Multipattern matching

You can also do multiple patterns:

```gd
match x % 10:
	1, 3, 5, 7, 9: print("Odd")
	_: print("Even")
```

## Variable-based matching

We can catch the default variable in a variable, to then be able to use pattern guards:

```gd
match x:
	1: print("1")
	3: print("3")
	var n:
	    print(n) # Will fall here, n = x. Useless alone
```

You can put conditions on cases. A parity check match can be done easily with:

```gd
match x:
	var odd when odd % 2 == 1: print("Odd")
	_: print("Even")
```

## Array matching

You can match other datatypes with `operator==` overload, even arrays & dicts:

```gd
var arr: Array[int] = [1, 2]

match arr:
	[]: print("Empty")
	[0, 0]: pass
	[_, 0]: pass
	["Hello", 2]: pass # Multiple types!
	[0, _]: pass
	[var x, var y] when y == 2*x: print("Done") # This is true
	[var x, ..] when x > 0: print("First element of array is positive") # Also true but top case won
```

`..` is a container wildcard, must be at the END of datatype.

## Dictionary matching

You can use the same syntax as arrays, but with `{}` instead:

```gd
var dict: Dictionary = {"a": 1, "b": 2}

match dict:
	{}: print("Empty")
	{"a": 1}: print("Only a")
	{"b": 2}: print("Only b")
	{"a", "b", "c"}: print("Has keys a, b & c")
	{"a": var val, ..}: print("Has several keys, including key a with value " + str(val)) # This is true
```