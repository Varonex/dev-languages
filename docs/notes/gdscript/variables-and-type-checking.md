# Variables declaration and type checking

A variable can be declared in two distinct scopes.

## Global scope

The variable becomes a **field** of the class the file describes.

## Nested scope

The variable is local to its parent scope.

The keyword `var` is used:
```gd
var my_var
```

You can assign a value to it on the spot:
```gd
var my_var = 2
```

You can also give it a type:
```gd
var my_var: int = 2
```

If the value is precised on the spot, you can make the compiler infer the type for yourself:
```gd
var my_var := 2 # Type is inferred. Slower than static typing !
```

A variable is always accessible throughout its original scope. You can define variables as constants by doing:
```gd
const MY_VAR: int = 2 //Defined as constant. It must be directly initialized
```
`const` variables are static by default. See class post.