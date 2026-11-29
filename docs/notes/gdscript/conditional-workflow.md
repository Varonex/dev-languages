# Conditional Workflow

## If/elif/else

You have `if`, `elif`, and eventually `else`. This is an example workflow:

```gd
var i: int = 3

if i == 1:
	# Code
	pass

elif i == 2:
	//Code
	pass

elif i == 3:
	//Code
	pass

...

else:
	//Code
	pass
```

The boolean operators are as follow:

```gd
and, &&
or, ||
not, !
==
!=
>, >=
<, <=
```

## Ternary operator

The ternary comparison operator is written as follow:

```gd
true if cond else false

# Example
var i: int = 3 if true else 2 //Equals 3
```