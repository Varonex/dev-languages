# Class definition

A .gd file will always define an anonymous class. That being said, everything you write in a file will be part of the implicit declared class.

!!! warning "Polymorphism"
	Polymorphism is **not** supported.

## Access specifiers

Access specifiers are not a thing, everything is supposed public.

## Fields

Fields are simple variables that belong to the global scope:

```gd
var my_field: int
```

Of course properties can be used here.

## Methods

Methods are functions that are defined within the file:

```gd
func my_method() -> void:
	# Code here
	pass
```

## Static vs inbuilt

Inbuilt fields/methods are elements that will belong to instances of the class, whereas static belongs to the class directly.
`const` variables are static by default.

A static variable & method:

```gd
static var my_var: int
# Accessed via <class>.my_var

static func my_func() -> void:
	# Code
	pass

# accessed via <class>.my_func
```

## Constructor

You can elaborate the base constructor as follow:

```gd
func _init(...params) -> void:
	# Constructor code here
	pass
```

To add additional constructors, use static functions:

```gd
static func from_int(p_int: int) -> <class>
	# Code
	pass
```

## Inheritance

You can extend a class by precising this:

```gd
extends <baseclass>
```

No need to mark methods as virtual whatsoever, all methods are overridable thanks to their name.

You can access super methods thanks to `super`:

```gd
# Reference parent function
func do_something() -> void:
  super() # References doSomething in parent class, same as super.do_something()

func do_something_2() -> void:
  super.do_something() # Can cross reference obviously, but here "super()" would be a call to super.do_something_2()
```

## Make class accessible everywhere

To make sure your class is instantiable/usable from other classes, you need to give it a name by doing:

```gd
class_name <class>
```

## Inner classes

You can define inner classes by doing this:

```gd
class <class>:
	# Local fields/methods here
	pass
```

This class will be usable from the file.