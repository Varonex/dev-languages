# Functions

A function can be declared in the global scope with an identifier. Lambdas are `Callable` objects that you can define as you wish.

## Declaration

A function is header looks like this:

```gd
# Without types
func my_func(param_a, param_b):
	# Content indented here
	pass

# With types
func my_func(param_a: int, param_b: String) -> void:
	# Content indented here
	pass
```

Functions can be called by passing arguments to it:

```gd
my_func(3, "Hello")
```

## Empty block

An empty block is defined by a block heading (a function, an if statement, a for loop, ...). Since contents cannot be empty, you need to use the `pass` keyword to solve this issue:

```gd
func my_func() -> void:
	pass
```

## Lambdas

Functions can be converted in `Callable` instances, which are objects storing an object & a signature to the function:

```gd
var my_callable: Callable = Callable.new(self, "my_func") # 'self' is equivalent to 'this', it's the implicit object

# Call the function
my_callable.call(3, "Hello")

# There are other methods to do that, which are +/- useful depending on the context
```

Last but not least, lambdas (aka anonymous functions) exist, they're one line only though:

```gd
func(x): return 3*x
```

## Default values

Functions can hold params with default values. As in most languages, it goes from right to left.

```gd
func default(a: int, b: int = 5) -> void:
	return a * b
```

## Variable declaration (vararg)

Vararg functions are to be declared with `...` as a prefix:

```gd
func variable(...args: int) -> void:
  print(args) // Outputs an array
```

Here, `args` is an array. This does not work with signal declarations.

!!! warning "Limitations"
	We can't type `...args` with nested types as `...args: Array[int]` or `...args: Dictionary[String, int]`. This is probably because then `...args` will be considered as `Array[T]`, with `T` the type in the function definition, and nested types is not allowed.

## Breakpoint

The keyword `breakpoint` will act like an effective runtime breakpoint, so that your editor will allow its use. Useful in case you cannot add a breakpoint via the editor tray.