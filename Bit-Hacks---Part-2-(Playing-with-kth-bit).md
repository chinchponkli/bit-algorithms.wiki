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