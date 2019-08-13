## Unset the rightmost set bit of a number

For a given number ```n```, the expression `n & (n - 1)` unsets the rightmost set bit.

Let us say `n = 24`.

Binary representation of 24 --> `11000`
Binary representation of 23 --> `10111`   (Can be simply obtained by flipping bits including and after the rightmost set bit)

Since, all the bits including and after the rightmost set bit are flipped we can do `bitwise and` to unset the righmost set bit.

```python
def unsetRightmostSetBit(n):
    return n & (n - 1)
```

## Find position of the rightmost set bit
You now have a number with rightmost bit set and righmost bit unset. Just do their `bitwise xor` to get a having only one set bit which is the rightmost bit in original number. A simple `log<sub>2</sub>n + 1` will give you the position.

```python
import math

def findRightmostSetBitPosition(n):
    return math.log(n ^ (n & (n - 1)), 2) + 1
```

## Find number of set bits in a number

Keep unsetting righmost set bit till the number becomes 0 and keep a count.

```python
def findNumberOfSetBits(n):
    count = 0
    while n != 0:
        count += 1
        n = n & (n - 1)
    return count
```

## Check if a given number is power of 2

A number is power of 2 if it has only one set bit. So, on unsetting the righmost bit the number shall become 0. This works only for positive integers and fails for n = 0. So, we explicitly put a check for `n > 0`

```python
def isPowerOf2(n):
    return n > 0 and n & (n - 1) == 0
```