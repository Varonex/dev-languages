# Properties

Properties are **allocated** variables with interfaces that help to program get/set operations. Be careful of recursion while programming them.

You can write a property that way:

```gd
var my_property: int:
  get:
    return my_property

  set(value):
    my_property = value
```

Obviously, **within the property**, read/write operations on the property do NOT call `get`/`set`, as it would create a recursion. This behavior differs from C#.

Note that get_my_property & set_my_property are both functions defined somewhere.

You can of course only define the operations you want:
```gd
var my_property: int:
  get:
    return my_property

# Or
var my_property: int:
  set(value):
    my_property = value
```

Attempting to use functions within get/set, & if those functions read/write those properties, will cause an infinite recursion:

```gd
var my_property: int:
  get:
    return run_code() # Calls function run_code

func run_code() -> void:
  return my_property # Calls my_property.get
```

This causes an infinite birecursion.

If you have defined functions for the behaviors, you can reuse them:

```gd
var my_int: int:
	get = get_int, set = set_int

func get_int() -> int:
	return ...

func set_int(v: int) -> void:
	...
```