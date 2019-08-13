## Swap two numbers without using a third variable

This hack uses following properties of xor; `x ^ x = 0` and `x ^ 0 = x`

```python
def swap(a, b):
    a = a ^ b    # a stores a ^ b
    b = a ^ b    # b stores a ^ b ^ b = a ^ 0 = a
    a = a ^ b    # a stores a ^ b ^ a = b ^ 0 = b
```

However, in python you can also swap values of two variable like this:

```python
a, b = b, a
```

## Check if a given integer is even or odd

A number in its binary representation has least significant bit as 0 is even and 1 as odd. To check this we can take `bitwise and` of the number with 1.

```python
def isOdd(n):
    return (n & 1) == 1
```

## Detect if two integers have opposite sign or not

In computers the sign of a number is indicated by the leftmost bit. For negative numbers it is 1 and forpositive numbers it is 0. We can simply use `bitwise xor` on two numbers. If the result is negative numbers are of opposite signs as `1 ^ 0 = 1` else same sign. It assumes that 0 is a positive number.

```python
def isOppositeSign(a, b):
    return (a ^ b) < 0
```

## Add 1 to a given integer

This is a bit tricky. When you add 1 to a number all the set bits before first unset bit (from least significant bit to most significant bit) are set to 0 and the first unset bit is set. In other words you flip all the bits right to the first unset bit including the first unset bit.

Let us add 1 to 11.

`11 -> 10011 (First unset bit is third from right. Flip them all) -> 10100 -> 12`

Mathematically, 

`-x = ~x + 1` (Negative numbers are stored as two complement. Flip all bits and add 1). 
Now, `~x = -x - 1 ==> -~x = x + 1`. The expression `-~x` adds 1 to a given integer.

```python
def addOne(n):
    return -~n
```