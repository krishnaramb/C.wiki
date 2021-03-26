### Bit Hacking

### Contents:
1. [BitWise Operations](#bitwise-operations)
2. [Bit Hack #2. Test if the n-th bit is set](#bit-hack-1-check-if-the-integer-is-even-or-odd)
3. [ Bit Hack #7 Count set bits in an integer](#bit-hack-7-count-set-bits-in-an-integer)
4. [Important formula](#important-formula)
5. [google interview](#google-interviewmit-courseware)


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

###  Bit Hack #7 Count set bits in an integer
Write an efficient program to count number of 1s in binary representation of an integer
```
example:
Input : n = 6
Output : 2
Binary representation of 6 is 110 and has 2 set bits

Input : n = 13
Output : 3
Binary representation of 11 is 1101 and has 3 set bits
```


1. Simple Method Loop through all bits in an integer, check if a bit is set and if it is then increment the set bit count. See below program.

```C
/* Function to get no of set bits in binary
   representation of passed binary no. */
unsigned int countSetBits(unsigned int n)
{
  unsigned int count = 0;
  while(n)
  {
    count += n & 1; //note that (n & 1) will return 1 or 0 depending upto the least signigicant bit
    n >>= 1;
  }
  return count;
}
```

what is the complexity of this approach?<br>
Time complexity: Theta(logn), since n has log(n) number of bits in binary representation <br>
Space complexity: 0(1)..i.e big 0 of 1 (space constant).

**Important obervation: upton subtracting 1 from any integer, we observe** <br>
1. the rightmost set bit becomes unset and<br>
2. all the bits on the right of the rightmost bit are flipped<br>



```C
/* Program to test function countSetBits */
int main()
{
    int i = 9;
    printf("%d", countSetBits(i));
    getchar();
    return 0;
}
```
Time Complexity: (-)(logn) (Theta of logn)

2. Brian Kernighan’s Algorithm:
Subtraction of 1 from a number toggles all the bits (from right to left) till the rightmost set bit(including the righmost set bit). So if we subtract a number by 1 and do bitwise & with itself (n & (n-1)), we unset the righmost set bit. If we do n & (n-1) in a loop and count the no of times loop executes we get the set bit count.
Beauty of the this solution is number of times it loops is equal to the number of set bits in a given integer.
```
1  Initialize count: = 0
 2  If integer n is not zero
    (a) Do bitwise & with (n-1) and assign the value back to n
        n: = n&(n-1)
    (b) Increment count by 1
    (c) go to step 2
 3  Else return count
```
Implementation of Brian Kernighan’s Algorithm:
```C
#include<stdio.h>

/* Function to get no of set bits in binary
   representation of passed binary no. */
unsigned int countSetBits(int n)
{
    unsigned int count = 0;
    while (n)
    {
      n &= (n-1) ;
      count++;
    }
    return count;
}

/* Program to test function countSetBits */
int main()
{
    int i = 9;
    printf("%d", countSetBits(i));
    getchar();
    return 0;
}
```
Time Complexity: O(logn)<br>
space complexity: O(1)<br>

3. Using the lookup:<br>
This will have constant time O(1). Pls refer to [ref4](http://www.geeksforgeeks.org/count-set-bits-in-an-integer/)



## Important formula:
* Use the following formula to turn off the rightmost 1-bit in a word, producing 0 if none (e.g., 01011000 -> 01010000):
```C
x & (x – 1)
```
This can be used to determine if an unsigned integer is a power of 2 or is 0: apply
the formula followed by a 0-test on the result.

* Use the following formula to turn on the rightmost 0-bit in a word, producing
all 1’s if none (e.g., 10100111 ->10101111):

```C
x | (x + 1)
```

* Use the following formula to turn off the trailing 1’s in a word, producing x if
none (e.g., 10100111 -> 10100000):
```C
x & (x + 1)
```
This can be used to determine if an unsigned integer is of the form `2^n-1` , 0, or all
1’s: apply the formula followed by a 0-test on the result.
* Use the following formula to turn on the trailing 0’s in a word, producing x if
none (e.g., 10101000 -> 10101111):
```C
x | (x – 1)
```
* Use the following formula to create a word with a single 1-bit at the position
of the rightmost 0-bit in x, producing 0 if none (e.g., 10100111 -> 00001000):
```C
¬x & (x + 1)
```
* Use the following formula to create a word with a single 0-bit at the position
of the rightmost 1-bit in x, producing all 1’s if none (e.g., 1010 1000 ->
11110111):
```C
¬x | (x – 1)
```
* Use one of the following formulas to create a word with 1’s at the positions of
the trailing 0’s in x, and 0’s elsewhere, producing 0 if none (e.g., 01011000 ->
00000111):
```
¬x & (x – 1), or
¬(x | –x), or
(x & –x) – 1
```
The first formula has some instruction-level parallelism.

* Use the following formula to create a word with 0’s at the positions of the
trailing 1’s in x, and 0’s elsewhere, producing all 1’s if none (e.g., 10100111 ->
11111000):
```C
¬x | (x + 1)
```
* **Use the following formula to isolate the rightmost 1-bit, producing 0 if none** :rose: This the most elegant formula once should remember :punch: :punch:
(e.g., 01011000 -> 00001000):
```C
x & (–x)
```
or we can use the following one

```c
x & (x -1) //this will reset the rightmost set bit
```

```c
x ^ (x & (x-1)) // now when we use XOR here, it will isolate the right most bit
```

we can even use this formula  to check whether a number is power of `2` or not as below
```c
return  ((x & (-x) == x) //i.e. there is only one set bit, then its a power of 2
```

* Find the position of right most set bit?
  - `log2(n) + 1`  where `n` is rightmost `1-bit` isolated number

* Use the following formula to create a word with 1’s at the positions of the
rightmost 1-bit and the trailing 0’s in x, producing all 1’s if no 1-bit, and the integer
1 if no trailing 0’s (e.g., 01011000 􀂟 00001111):
```C
x ^ (x – 1)
```
* Use the following formula to create a word with 1’s at the positions of the
rightmost 0-bit and the trailing 1’s in x, producing all 1’s if no 0-bit, and the integer
1 if no trailing 1’s (e.g., 01010111 􀂟 00001111):
```C
x ^ (x + 1)
```
* Use either of the following formulas to turn off the rightmost contiguous
string of 1’s (e.g., 01011100 ==> 01000000) [Wood]:
```C
(((x | (x – 1)) + 1) & x), or
((x & –x) + x) & x
```

These can be used to determine if a nonnegative integer is of the form 2^j – 2^k for
some j >= k >= 0: apply the formula followed by a 0-test on the result.


* Find the position of right most set bit?

### Google interview:(MIT courseware)
#### Q. How  can you quickly ompute   2^x?
Good answer: `1 << x `(1 left‐shifted by x)
#### Q. How  can you quickly etermine wether  numer i   o of  2?
Good answer: Check whether `x & (x ‐ 1) ` is .  If x is not an en power of 2 he 
highest  position  of x  with a  wll  also ae a    `x ‐ 1`; otherwise, x  wl be  10.0
and `x ‐ 1` will e 01...1; and'ing hm t ether  il retur  0

[1. http://www.catonmat.net/blog/low-level-bit-hacks-you-absolutely-must-know/](http://www.catonmat.net/blog/low-level-bit-hacks-you-absolutely-must-know/)

[2. http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetTable](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetTable)

[3. Hacker’s Delight](https://doc.lagout.org/security/Hackers%20Delight.pdf)

[4. http://www.geeksforgeeks.org/count-set-bits-in-an-integer/](http://www.geeksforgeeks.org/count-set-bits-in-an-integer/)

[5. http://courses.csail.mit.edu/iap/interview/Hacking_a_Google_Interview_Handout_3.pdf](http://courses.csail.mit.edu/iap/interview/Hacking_a_Google_Interview_Handout_3.pdf)
