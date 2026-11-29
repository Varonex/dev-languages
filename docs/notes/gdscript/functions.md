# Functions

A function can be declared in the global scope with an identifier. Lambdas are `Callable` objects that you can define as you wish.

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