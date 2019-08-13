The basic trick here employs creating a number whose only kth bit is set and rest of the bits are unset. This can be done by simple `left shift (<<)` operator:

```python
1 << (k - 1)
```

Let us call this number x<sub>k</sub>

## Check if kth bit is set for a number

Now, you have a number in which only kth bit is set as x<sub>k</sub>. If you do a `bitwise and` of this number with the input number n, you will get 0 if the bit is not set or x<sub>k</sub> if the bit is set.

```python
def isKthBitSet(n, k):
    return (1 << (k - 1)) & n != 0
```

## Set the kth bit

To set the kth bit you just need to do `bitwise or` with x<sub>k</sub>.

```python
def setKthBit(n, k):
    return (1 << (k - 1)) | n
```

## Unset the kth bit

To unset the kth bit, you need to do a `bitwise and` with all bits of x<sub>k</sub> flipped.

```python
def unsetKthBit(n, k):
    return ~(1 << (k - 1)) & n
```

## Toggle the kth bit

To toggle the kth bit, you need to do a `bitwise xor` with x<sub>k</sub>

```python
def toggleKthBit(n , k):
    return (1 << (k - 1)) ^ n
```