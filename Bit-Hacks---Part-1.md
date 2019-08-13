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
```