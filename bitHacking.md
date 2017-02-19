### Bit Hacking


### BitWise Operations:
### Assumptions
The individual bits of 'x' are named b7, b6, b5, b4, b3, b3, b2, b1 and b0. The bit b7 is the sign bit (the most significant bit), and b0 is the least significant.
```
&   -  bitwise and
|   -  bitwise or
^   -  bitwise xor
~   -  bitwise not
<<  -  bitwise shift left
>>  -  bitwise shift right
```
### Bit Hack #1. Check if the integer is even or odd.
```C
if ((x & 1) == 0) {
  x is even
}
else {
  x is odd
}
```
Actually, here we are testing if the first  bit is set or not. `(x & 1)`. <br>
So, to test if any bit is set or not, just do logical AND operation with the shifted version of 1.


### Bit Hack #2. Test if the n-th bit is set.
```C
if (x & (1<<n)) {
  n-th bit is set
}
else {
  n-th bit is not set
}
```
Here, we are left shifting 1 by n thus generating all zeros except 1 in the nth bit, and further ANDing with the number.

#### example1,  if you shift 1 several positions to the left:
```
1         00000001    (same as 1<<0)
1<<1      00000010
1<<2      00000100
1<<3      00001000
1<<4      00010000
1<<5      00100000
1<<6      01000000
1<<7      10000000
```

### Bit Hack #3. Set the n-th bit.
```C
y = x | (1<<n)
```

### Bit Hack #4. Unset the n-th bit.
```C
y = x & ~(1<<n)
```

The important part of this bithack is the `~(1<<n) `trick. It turns on all the bits except n-th.
### example2
```
~1        11111110  (same as ~(1<<0))
~(1<<1)   11111101
~(1<<2)   11111011
~(1<<3)   11110111
~(1<<4)   11101111
~(1<<5)   11011111
~(1<<6)   10111111
~(1<<7)   01111111
```

### Bit Hack #5. Toggle the n-th bit.
```C  
y = x ^ (1<<n)
```
This bit hack also uses the wonderful **"set n-th bit shift hack"** but this time it XOR's it with the variable 'x'. The result of XOR-ing something with something else is that if both bits are the same, the result is 0, otherwise it's 1. How does it toggle n-th bit? Well, if n-th bit was 1, then XOR-ing it with 1 changes it to 0; conversely, if it was 0, then XOR-ing with with 1 changes it to 1. See, the bit got flipped.

### Bit Hack #6. Turn off the rightmost 1-bit.

```C
y = x & (x-1)
```
**Interesting:** This bit hack turns off the rightmost one-bit. For example, given an integer 00101010 (the rightmost 1-bit in bold) it turns it into 00101000. Or given 00010000 it turns it into 0, as there is just a single 1-bit.

#### example2
```
    01010111    (x)
&   01010110    (x-1)
    --------
    01010110

    01011000    (x)
&   01010111    (x-1)
    --------
    01010000

    10000000    (x = -128)
&   01111111    (x-1 = 127 (with overflow))
    --------
    00000000

    11111111    (x = all bits 1)
&   11111110    (x-1)
    --------
    11111110

    00000000    (x = no rightmost 1-bits)
&   11111111    (x-1)
    --------
    00000000
```
Why does it work?

If you look at the examples and think for a while, you'll realize that there are two possible scenarios:

1. The value has the rightmost 1 bit. In this case subtracting one from it sets all the lower bits to one and changes that rightmost bit to 0 (so that if you add one now, you get the original value back). This step has masked out the rightmost 1-bit and now AND-ing it with the original value zeroes that rightmost 1-bit out.

2. The value has no rightmost 1 bit (all 0). In this case subtracting one underflows the value (as it's signed) and sets all bits to 1. AND-ing all zeroes with all ones produces 0

[1. http://www.catonmat.net/blog/low-level-bit-hacks-you-absolutely-must-know/](http://www.catonmat.net/blog/low-level-bit-hacks-you-absolutely-must-know/)

[2. http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetTable](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetTable)

[3. Hacker’s Delight](https://doc.lagout.org/security/Hackers%20Delight.pdf)
