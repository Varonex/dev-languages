# Arrays

Arrays are a datatype which associates values with numeric indices. Said indices start at 0. Values can be mixed, but you can constrain them with types.

## Definition

An array is constructed like this:

```gd
Array()
[]
```

An array can have a strict type, albeit not complex as nested collections aren't supported:

```gd
var arr: Array[int] # Contains integers
var arr2: Array[float] # Contains floats
var arr3: Array[String] # Contains strings

var arr4: Array[Array] # Contains arrays
var impossible: Array[Array[int]] # Impossible, nested collections not supported.
```

Indexing a value is quite simple:

## Access

```gd
var arr: Array[int] = [1, 2, 3]
print(arr[1]) # 2
```

Checking if a value is in an array is simple:

```gd
if 3 in arr: # true, 3 is indeed in array arr
```

Setting a value is also quite simple:

```gd
arr[2] = 1

# arr = [1, 1, 3]
```

Note that this writing only works if the index already exists. Trying to write in unallocated space won't work. Accessing an index which is out of bound will cause an error.

## Insertions

You can still append content by doing:

```gd
arr.append(4) # Allocates more memory

# arr = [1, 1, 3, 4]
```

This will reallocate memory to make sure the array has enough space. It is not dynamic.

You can also use:

```gd
arr.insert(0, -1) # position = 0, value = -1

# arr = [-1, 1, 1, 3, 4]
```

## Size

Array size can be indexed with:

```gd
t.size()
```

Resizing the array is always possible, via:

```gd
t.resize(size: int)
```

## LIFO/FIFO

Have fifo/lifo operations:

```gd
t.pop_front() # extracts like fifo
t.pop_back() # extracts like lifo

t.push_front(value: Variant) # insert at head
t.push_back(value: Variant) # insert at last, same as append()
```

Removing with shifting is done via:

```gd
t.remove_at(position: int)
```

You can try to find using different techniques. Different algorithms are implemented, check docs for further instructions.

## Erasing

Erasing from an array goes as follow:

```gd
t.erase(value) # Removes the first occurrence of value

t.remove_at(index) # Removes the entry at idndex
```