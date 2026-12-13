# Functions

A function can be declared in the global scope with an identifier. Lambdas can be created within variables.

## Declaration

A function is header looks like this:

```cs
int myFunction(int a, int b)
{
	return a + b;
}

// Or also
int myFunction(int a, int b) => a + b;
```

You can then call the function with:

```cs
myFunction(2, 3);
```

## Lambdas

You can create quick functions that have no names:

```cs
Func<int, int, int> myLambda = (int a, int b) => {
	return a + b;
};

// Or also
var myLambda = (int a, int b) => a + b;

// There is also the Action<T> type
Action<string> log = (string msg) => Console.WriteLine(msg);
```

## Local functions

You can define local functions within functions:

```cs
void a() {
	void b() { ... }
	b();
}
```

## Default values

Functions can hold params with default values. As in most languages, it goes from right to left:

```cs
int defaultFunc(int a, int b = 5) => a + b;
```

The `default` keyword will give the default value of the datatype:

```cs
int defaultFunc(int a, int b = default) => a + b; // Here, b is 0 by default
```

For reference types, the default is `null`. For value types, the default is the value filled with `0`.

## Variable declaration (vararg)

Vararg functions are to be declared with `params` as a prefix, alongside an array type:

```cs
void myFunction(string mandatoryParam, params int[] values)
{ ... }
```