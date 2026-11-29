# Signals & Await

Signals are used to link objects's behaviors together, and dynamically know when an event happened.

## Definition

You can create a signal via the `signal` keyword:

```gd
signal test
signal test() # Equivalent

signal with_one_param(a: int)
signal with_params(a: int, b: String)
```

You can then emit those signals with `emit`:

```gd
with_params.emit(1, 2)
```

## Connect to a signal

You can connect to signals via `connect` and `disconnect`, you can also pass connect flags:

```gd
with_params.connect(func(c: int, d: int): pass)
with_params.connect(_callback, CONNECT_ONESHOT)
with_params.disconnect(_callback)
```

## Awaiting a signal

Eventually, you can await signals:

```gd
await test
```

The signal can "return" the value in the shape of a single element/array (in case of tuples) when awaiting. This is useful whenever you want to fetch back the result:

```gd
var res: int = await with_one_param
var res2: Array[int] = await with_params
```

If a function needs to await another, which itself is awaiting a signal, the return value of the function will be retrieved:

```gd
signal test(val: int)

func one_deep() -> int:
	return await test

func two_deep() -> void:
	print(await one_deep()) # Prints the value

...
test.emit(5) # Prints 5
```