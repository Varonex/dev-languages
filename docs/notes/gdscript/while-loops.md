# While Loops

While loop will execute code if a condition is met. It first check the condition & then reads the block if it happens to be true, and does that until the condition is false.

```gd
var i: int = 0

while i < 10:
	i += 1
	print(i) # 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

Works with `break` and `continue` keywords. Reminder, `break` stops the loop entirely and `continue` jumps to next loop iteration.