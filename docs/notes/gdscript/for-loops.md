# For Loops

For loops can iterate through arrays & dictionaries.

## Arrays

Looping through an array can be done like this:

```gd
for x: int in [1, 3, 5]:
	print(x)

# Output:
# > 1
# > 3
# > 5
```

`x` will get the value what the array contains. Note that the order is kept. This is the default behavior of `for` loops. We will have to use specific methods in order to loop more complex elements.

To loop using indices, you'd do:

```gd
var arr: Array[int] = ["a", "b", "c"]

# Looping through indices. size() returns a number. Refer to range() function to understand what's going on
for index: int in arr.size():
	print(arr[index])

# Equivalent to, since it iterates over VALUES of an array
for value: String in arr:
	print(value)
```

## Ranges

The `range` function is used to return an iterator over the specified params. This is the header of `range`:

```gd
func range(n: int) -> Array
func range(b: int, n: int, s: int = 1) -> Array
```

Calls with a single parameter will result in an array containing values within `[0, n[`. Note that n is **EXCLUDED**.

Calls with 2/3 params will generate an array containing values within `[b, n[`, with a step of `s`:

```gd
range(5) # [0, 1, 2, 3, 4]
range(2, 5) # [2, 3, 4]
range(2, 5, 2) # [2, 4]

range(10, 2, -2) # [10, 8, 6, 4]
```

Since `range` returns an array of int, you can obviously loop through this array, as described above:

```gd
for i: int in range(5):
	print(i) # 0, 1, 2, 3, 4
```

!!! tip "Range shorthand"
	A for loop defined on a single int will be interpreted as followed:

```gd
for i: int in 3:
	print(i) # 0, 1, 2

# Same as
for i: int in range(3):
	print(i) # 0, 1, 2
```

So those two forms are equivalent:

```gd
for i: int in arr.size():
	# Code
	pass

for i: int in range(arr.size()):
	# Code
	pass
```

It just avoids extra useless writing.

If the value is a float, then:

```gd
for i: int in 2.2:
	print(i) # 0, 1, 2
```

The transformation will be:

```gd
for i: int in range(ceil(2.2)):
	print(i) # 0, 1, 2
```

with `ceil(2.2) = 3`.

## Continue / Break

`continue` will jump to next iteration:

```gd
for i: int in range(0, 10, 2):
	print(i) # 0, 2, 4, 6, 8

# With continue
for i: int in range(10):
	if i % 2 == 1: # Obviously I'd write i%2==0:print(i) but it's for the sake of the example
		continue

	print(i) # 0, 2, 4, 6, 8
```

Break stop execution:

```gd
for i: int in range(10):
	if i == 5:
	    break

	  print(i) # 0, 1, 2, 3, 4
```

## Dictionaries

Looping through a dictionary can be done like this:

```gd
var dict: Dictionary = {
	a = 1,
	b = 2,
	c = 3,
}

for key: String in dict:
	print(key) # a, b, c
```

By default, a dictionary gets looped through its **keys**. That means you can fetch both the key & the value using `dict[key]`.

An equivalent writing would be:

```gd
for key: String in dict.keys():
	print(key) # a, b, c
```

Where `dict.keys()` is an array of ordered (by insertion\*) keys: `["a", "b", "c"]`.

To loop through values directly, you can do:

```gd
for value: int in dict.values():
	print(value) # 1, 2, 3
```

Where `dict.values()` is an array of ordered (by insertion\*) values: `[1, 2, 3]`.

## Strings

Cycling through individual characters is made like this:

```gd
for i in "Hello":
	print(i) # H, e, l, l, o
```