# Variables declaration and type checking

A variable can be declared in two distinct scopes.

## Global scope

The variable becomes a **field** of the class the file describes.

## Nested scope

The variable is local to its parent scope.

The type is placed before the identifier:

```cs
int myInt;
int myInt = 5;
```

The keyword `var` is used whenever you want to let the compiler infer everything during the build. This of course requires a value to be assigned:

```cs
var myInt = 3;
var myInt = getInt();
```

You can also define variables with a keyword name by using `@` :

```cs
var @var = 5; // var is a keyword, and can be put as a variable name
```

## Nullable value

Some default values cannot accept `null` by default. To allow such value, you can do:

```cs
int? canBeNull = null;
```

In the background, it uses the `Nullable<T>` shortcut. So `k?` is `Nullable<k>`.

## Null-check access shortening

Instead of checking for a null value prior to accessing a variable, you can do:

```cs
MyObject obj = null;

// Old way
if (obj != null)
	obj.method();

// New way
obj?.method();
```

## Null-forgiving operator

Whenever the language expects a value to be defined directly, you can mark it as not receiving it *yet*:

```cs
MyClass MyField = null!
```

## Type checking

Verifies is a variable is of the precised class, or any class that inherits from it:

```cs
MyClass A;

if (A is MyClass) // Checks if the object is of class "MyClass"
{ ... }

if (A is MyClass AMyClass) // Same as above, but defines a temporary variable that is contained to the following scope
{ ... }
```

## Type casting

You can write standard cast like:

```cs
int k = (int)5.2; // Standard unsafe cast
```

You can also use the `as` keyword that returns null in case of failure:

```cs
int? k = "Bonsoir" as int?; // Puts null in the variable

if (k != null)
{ ... }
```