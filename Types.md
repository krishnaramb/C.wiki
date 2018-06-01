## Some questions from K&R (Kernighan and Ritchie)
**Q1. Write a program to determine the ranges of char, short, int, and long
variables, both signed and unsigned, by printing appropriate values from
standard headers and by direct computation. Harder if you compute them:
 determine the ranges of the various floating-point types. (K&R)**

```C
//program:1
#include <stdio.h>
#include <limits.h>

/*determining the range of types: */
int main()
{
  printf ("signed char min = %d\n",SCHAR_MIN);
  printf ("signed char max =  %d\n",SCHAR_MAX);
  printf("signed int max = %d\n", INT_MAX);
  printf("signed int min = %d\n", INT_MIN);
  printf("unsigned int max = %u\n",UINT_MAX);
  printf("--------------------------\n");
  printf ("signed char max = %d\n",(char)((unsigned char) ~0 >> 1));
  printf ("unsigned int max = %u\n", (unsigned int)~0);
  printf("singed int max = %d\n", (int)((unsigned int)~0 >> 1));
  return 0;
  /*
  OUTPUT
signed char min = -128
signed char max =  127
signed int max = 2147483647
signed int min = -2147483648
unsigned int max = 4294967295
--------------------------
signed char max = 127
unsigned int max = 4294967295
singed int max = 2147483647

Press any key to continue . . .

  */
}

```
The ANSI C standard for C specifies that the ranges be defined in `limits.h`.
The range may vary from machine to machine because the sizes for `short`, `int`, `long` vary
for different hardware. **Note finding the range using the bitwise operator is more tricky.**

**Q2. Find the subtle bug in the following program? (Peter Van Der Linden)**
```C
//program:2
#include <stdio.h>
int array [] = {23, 34,12,17,204,99,16};
#define TOTAL_ELEMENTS (sizeof(array)/sizeof(array[0]))
int main (void)
{
  int d = -1, x;
  if (d <= TOTAL_ELEMENTS -2)
  {
    x = array[d+1];
  }
  printf("End of main");
  return 0;
}
```
The statement inside the `if` statement is never true here in the above code. Note that the type returned from the
**`sizeof` operator is always `size_t`(C Language reference manual).** :heart:

## Arithmetic Conversions (C Language Reference manual)
Many types of operations in C require two operands to be converted to a
common type. Two sets of conversion rules are applied to accomplish this
conversion. The first, referred to as the integral promotions, defines how
integral types are promoted to one of several integral types that are at least as
large as int. The second, called the usual arithmetic conversions, derives a
common type in which the operation is performed.

### Integral Promotions
ANSI C converts all char and short operands, whether signed or
unsigned, to int. Only operands of type unsigned int, unsigned long,
and unsigned long long may remain unsigned.

### Usual Arithmetic Conversions
The following subsections describe the set of conversion rules ordered in decreasing
precedence. In any particular case, the rule that applies is the first whose
conditions are met.
Each rule specifies a type, referred to as the result type. Once a rule has been
chosen, each operand is converted to the result type, the operation is performed
in that type, and the result is of that type.

### ANSI C Conversion Rules
The ANSI C rules are as follows:
* If any operand is of type long double, the result type is long double.
* If any operand is of type double, the result type is double.
* If any operand is of type float, the result type is float.
* The integral promotions are performed on each operand as follows:

|If one of the operands is of type:| The result is of type:|
|---|---|
|unsigned long long |unsigned long long|
|unsigned long| unsigned long|
|long| long|
|unsigned int| unsigned int|
|otherwise| int|


If we mix `unsigned int` with `signed int` in any operation, `signed int` will be promoted to `unsigned int` which is very very risky :heart: :boom: Example is program:1 above.    

**(from K&R pg 43)**   
Implicit arithmetic conversions work much as expected. In general, if an operator like `+` or `*` that takes two operands (a binary operator) has operands of different types, the "lower" type is promoted to the "higher" type before the operation proceeds. The result is of the integer type. Section 6 of Appendix A states the conversion rules precisely. **If there are no unsigned operands, however, the following informal set of rules will suffice:** :boom: :heart: :coffee: :sunny:
* If either operand is `long double`, convert the other to `long double`.
* Otherwise, if either operand is `double`, convert the other to `double`.
* Otherwise, if either operand is `float`, convert the other to `float`.
* Otherwise, convert `char` and `short` to `int`. :boom:
* Then, if either operand is `long`, convert the other to `long`.    

Conversion rules are more complicated when `unsigned` operands are involved. The problem is that comparisons between `signed` and `unsigned` values are machine-dependent, because they depend on the sizes of the various integer types. For example, suppose that `int` is `16` bits and `long` is `32` bits. Then `-1L < 1U`, because `1U`, which is an `unsigned int`, is promoted to a `signed long`. But `-1L > 1UL` because `-1L` is promoted to `unsigned long` and thus appears to be a large positive number. :sparkling_heart:

Conversions take place across assignments; the value of the right side is converted to the type of the left, which is the type of the result. :boom:

A character is converted to an integer, either by sign extension or not, as described above.

Longer integers are converted to shorter ones or to chars by dropping the excess high-order bits. Thus in
```C
int i;
char c;
i = c;
c = i;
```
The value of `c` is unchanged. This is true whether or not sign extension is involved. Reversing the order of assignments might lose information, however. Please read all of these in detail from K&R. It will give you the insight.

**Analysis**  :heart:  
`2` is integer constant whose type is  `int`. (see K&R for integer constant. Other constants are floating constant, character constant, enumeration constant, string constant or string literals). As mentioned earlier, the type of TOTAL_ELEMENTS is `unsigned int` because of the type of `sizeof` operator (which is `size_t` :boom:). Refering to the above table for the conversion rule, if any of the operand is `unsigned int`, other will get promoted to `unsigned int` as well. Using the same argument, `d` will get promoted to `unsigned int`.  Now the question is, how does the `int` value of `-1` get converted to `unsigned int`. Assume `int` is taking `32` bit. so `-1` should be stored in the location of `32` bit in `2's complement` form. In Hex, the 2's complement of `-1` is `0x FFFF FFFF`. Now after the conversion to `unsigned int` type, the same number `0x FFFF FFFF` will be used as unsigned value which is huge and comes to be `4294967295` which is also the max value that an `unsigned int` can hold.  
**Q. Consider the function getbits(x,p,n) that returns the (right adjusted) n-bit field of x that begins at position p. We assume that bit position 0 is at the right end and that n and p are sensible positive values. For example, getbits(x,4,3) returns the three bits in positions 4, 3 and 2, right-adjusted.(K&R)**
```C
/* getbits: get n bits from position p */
unsigned getbits(unsigned x, int p, int n)
{
  return (x >> (p+1-n)) & ~(~0 << n);
}
```
The expression `x >> (p+1-n)` moves the desired field to the right end of the word. `~0` is all 1-bits; shifting it left `n` positions with` ~0<<n` places zeros in the rightmost `n` bits; complementing that with `~` makes a mask with ones in the rightmost `n` bits.

The ~ bitwise 1's complement operator doesn't change the value of the operand
* setting x to a pattern with all the bit setbits
  * `x = 0xffffu  /*1111 1111 1111 1111*/` into x  assuming is 16 bit but it fails if x is more than 16 bit `/*...000 1111 1111 1111 1111*/`
  * The operation `x = ~0u  /*...1111 1111 1111 1111*/ `always succeeds because the compiler determines the width of right operand
* setting bit pattern with bits 2^15, 2^1 and 2^0 cleared and all other bit sets
    * `x = 0x7ffcu/*0111 1111 1111 1111 1100 */.`  It fails if x is more than 16 bits wide
    * create ones in that position `/*1000 0000 0000 0000 0011*/` i.e `0x8003u`
    * now complement this one. `x = ~0x8003u /*...1111 0111 1111 1111 1111 1100 */`


**Q3. Write a function `setbits(x,p,n,y) `that returns x with the n bits that begin at position p set to the rightmost n bits of y, leaving the other bits unchanged.(K&R 2-6)**  
![pointers](images/section_of_bit_copy.PNG)

**Soln**  
xxx.xnnnx.xxx  -->x  
yyy...........ynnn  -->y
```c
//produces the required bit patterns to be copied into x.
~(~0<<n) & y
//now shift upto the position p so that we can do bitwise OR operation with x which will copy  
 //the bit pattern to x
 (~(~0<<n) & y) << p+1
 //now do or with x
 ( (~(~0<<n) & y) << p+1) | x
```

**Q4. Write a function `invert(x,p,n) `that returns x with the n bits that begin at position p inverted (i.e., 1 changed into 0 and vice versa), leaving the others unchanged.(K&R 2-7)**     
**Soln**  
xxxxnnnnxxx--> need to invert all n's   
**note for toggling bits always use xor-**-> keep 1s to the positions where toggling is required
and 0s elsewhere and do bitwise XOR operation( same chha bhane true hunchha diff chha bhane flase hunchha)
* we need to have the bit pattern `0000111100` to xoring to x
* ~0 << n
* ~(~0 << n)
* (~(~0 << n)) << p+1
* ((~(~0 << n)) << p+1) ^ x

**Q5. Write a function `rightrot(x,n) `that returns the value of the integer x rotated to the right by n positions.(K&R 2-8)**  

**Q6. Implementation of the function atoi(eg. K&R ch2.7)** example showing character to integer conversion.  
```C
/* atoi: convert s to integer */
int atoi(char s[])
{
  int i, n =0;
  for (i = 0; i >= '0' && i <= '9'; ++i)
  {
    n = 10 * n + (s[i] - '0');
  }
    return n;
}
```
**Q7. Implementation of lower, which maps a single character to lower case for the ASCII character set. (K&R ch 2.7)**
```C
/* lower: convert c to lower case; ASCII only */
int lower (int c)
{
  if (c >= 'A' && c <= 'Z')
    return c + 'a' - 'A';
  else
    return c;
}
```
The standard header `<ctype.h>,` defines a family of functions that provide tests and conversions that are independent of character set. For example, the function `tolower` is a portable replacement for the function `lower` shown above.  
There is one subtle point about the conversion of characters to integers. The language does not specify whether variables of type `char` are `signed` or `unsigned` quantities. **When a `char` is converted to an `int`, can it ever produce a negative integer?** The answer varies from machine to machine, reflecting differences in architecture. On some machines a char whose leftmost bit is 1 will be converted to a negative integer ("sign extension"). On others, a char is promoted to an int by adding zeros at the left end, and thus is always positive.

The definition of C guarantees that any character in the machine's standard printing character set will never be negative, so these characters will always be positive quantities in expressions. But arbitrary bit patterns stored in character variables may appear to be negative on some machines, yet positive on others. For portability, specify `signed` or `unsigned` if non-character data is to be stored in `char` variables.

**Q8. Implement the function `squeeze(s,c)` which removes all occurrene of the character `c` from the string `s`. (K&R  pg 47)**

```C
void squeeze(char s[], int c)
{
  int i, j;
  for (i = j = 0; s[i] != '\0', i++)
  {
    if (s[i] != c )
    {
      s[j++] = s[i];
    }
  }
  s[j] = '\0';
}
```
This is inplace squeezing. Its run time is O(n) where n is the size of the string. Running two pointers to the same array is always helpful. :heart: :boom:

**Q9: Implementation of `strcat(s,t)` function which concatenates string `t` at the end of string `s`**
```C
/* concatenates t to the end of s; s must be big enough */
void strcat(char s[], char t[])
{
  int i, j;
  /*find the end of s*/
  while (s[i] != '\0')
    i++;
  while(s[i++] = t[j++] != '\0'); /*'\0' of t will be copied to the s and  while loop terminates*/

}
```

**Q10. Write the alternative version of `squeeze(s1,s2)` that deletes each character in `s1` that matches any character in the string `s2`.**
```C
void squeeze(char s1[], char s2[])
{
  int i, j;
  for (i = 0; s1[i] != '\0'; i++)
  {
      int flag = 0;
      for (int k = 0; s2[k] != '\0'; k++)
      {
        if (s1[i] == s2[k])
        {
          flag = 1;
          break;
        }
      }
      if (flag != 1) //does not match
      {
        s1[j++] = s1[i];
      }
  }
  s1[j] = '\0';
}
```

```C
void squeeze(char s1[], char s2[])
{
  int i, j,k

  for (i = j =0; s1[i] != '\0'; i++)
  {
    for (k = 0; s2[k] != '\0' && s1[i] != s2[k];k++);
    if (s2[k] == '\0') //end of s2 reached --no match
    {
      s1[j++] = s[i];      
    }
  }
  s1[j] = '\0';

}
```

**Q11. Write the function `any(s1,s2)`, which returns the first location in a string `s1` where any character from the string `s2` occurs, or `-1 `if `s1` contains no characters from `s2`. (The standard library function `strpbrk` does the same job but returns a pointer to the location.)**
```C
int any(s1,s2)
{
  int i, j
  for (i =0 ; s1[i] != '\0'; i++)
  {
    for (j = 0; s2[j] != '\0' && s2[j] != s1[i]; j++);
    if (s2[j] != '\0') //matches
      return i;
  }
  return -1;
}
```
```C
int any(s1,s2)
{
  int i, j
  for (i =0 ; s1[i] != '\0'; i++)
  {
    for (j = 0; s2[j] != '\0'; j++)
        if (s1[i] == s2[j])
          return i;
  }
  return -1;
}
```
**Q12. Implement the function reverse which reverses the string in place (K&R pg example pg62)**
```C
#include <string.h>
void reverse(char s[])
{  
  int len, i, j, c;
  len = strlen(s);
  for (i = 0, j = len -1 ; i < j; i++, j--)
  {
    c = s[i];
    s[i] = s[j];
    s[j] = c;
  }

}
/*
Notes:
1. we are running two indices in parallel
2. assigning each character to an int variable (which is perfectly valid, refer char constant)
*/
```
**Q13. Write a function expand(s1,s2) that expands shorthand notations like a-z in the string s1 into the equivalent complete list abc...xyz in s2. Allow for letters of either case and digits, and be prepared to handle cases like a-b-c and a-z0-9 and -a-z. Arrange that a leading or trailing - is taken literally.(K&R exercise 3-3 pg 63)**

```C
/*expand: expand shorthand notation in s1 into string s2 */
void expand(char s1[], char s2[])
{
  char c;
  int i, j;
  i = j = 0;
  while ( (c = s1[i++]) != '\0') /*fetch a char from s1[] */
  {
    if ( s[i] == '-' && s[i+1] >= c)
    {
      i++;
      while (c < s[i])  /*expand the shorthand */
        s2[j++] = c++;
    }else
      s2[j++] = c;  /*copy the character */

  }
}
```
**what's the good thing about `size_t` type in C?**
  * `size_t` solves the portability problem
  * Early implementations of the C library stored object sizes in
objects of type `int` or `unsigned int`, as in:
  ```C
  int strlen();
  void *malloc(unsigned int n);
  ```
  * In time, this proved to be a source of portability problems...
**Consider an example:**
* **Consider a machine with 16-bit integers and 32-bit pointers:**
  - A 16-bit `unsigned int` can represent an object size up to 64K.
    - A `signed int` can represent only half of that.
  - A 32-bit pointer can access objects much larger than 64K.
* Suppose you declare a function such as `malloc` as:
  ```C
  void *malloc(unsigned int n);
  ```
* Then you limit the size of the largest allocation to only 64K.
  For greater flexibility, you should declare `malloc` as:
  ```C
  void *malloc(unsigned long int n);
  ```
* **Now, suppose you need to port your library to a platform with
16-bit integers and 16-bit pointers**.
* You want to maintain a single copy of the source code for both
targets
  - the original target with 16-bit integers and 32-bit pointers, and
  - the new target with 16-bit integers and 16-bit pointers.
* On both targets:
  - An `unsigned long int` occupies two 16-bit words.
  - Moving an `unsigned long int` requires two move instructions.
* This declaration still works on both targets:
  ```C
  void *malloc(unsigned long int n);
  ```
* However, on the second target, it wastes both speed and space:
  - The size of the largest allocation cannot exceed 64K.
  - Thus, the high-order half of the 32-bits will always be zero
  - The compiler will generate extra machine instructions to
  create and move those 16-bits of zeroes.
* **Standard C solved this problem by introducing a typedef called
`size_t`** :fire:

### `size_t` in C
* Numerous Standard C headers define `size_t`, including:
  - `<stddef.h>`
  - `<stdlib.h>`
  - `<string.h>`
* **By definition, `size_t` is the result of the built-in `sizeof` operator**. :sparkling_heart:
* It’s an **`unsigned integer` type**, possibly long, or even long long.
* **For any given platform, `size_t` is the smallest unsigned integer capable of representing
the size of the largest object that the platform can handle.** :sparkling_heart:

### size_t in C++
* Standard C++ defines `size_t` in various headers, including:
  - `<cstddef>`
  - `<cstdlib>`
  - `<cstring>`
* In C, `size_t` is a global name.
* In C++, it’s a member of namespace `std`.
* Otherwise, `std::size_t` in C++ is the same as `size_t` in C.
* `size_t` appears as a parameter and/or return type in numerous
functions, such as:
  ```c
  void *malloc(size_t);
  void *memcpy(void *, void const *, size_t);
  size_t strlen(char const *);
  ```
* **Use `size_t` as the type of an object, parameter or return type
representing an object size in bytes.**
  ```c
  int i = strlen("Hello"); // not recommended
  size_t s = strlen(", world"); // recommended
  ```

 **Unsigned vs. Signed Types**
* Unsigned integer arithmetic is modular:
  - When unsigned integer arithmetic overflows, the program
discards the high-order bits of the result.
  - In effect, unsigned arithmetic that overflows simply “wraps
around” to a small value.
* In contrast, signed integer overflow produces undefined
behavior.
* **Remember that unsigned integer overflow is modular, but signed
integer overflow yields undefined behavior.**



###  Exact width Types
* when you need an integer with a specific precision, you can try using typedefs defined in `<stdint.h>,` such as,
* `int8_t` --> a signed integer exactly 8 bits wide
* `uint8_t` --> an unsigned integer exactly 8 bits wide
* `int16_t` --> a signed integer exactly 16 bits wide
* ... and so on for 32 and 64

### Counting Up
* Here’s the common form for a loop in C that visits each element
in an array:
  ```c
  some_type x[N];
  for (int i = 0; i < N; ++i) {
  // do something with x[i]
  }
  ```
* In this example, it doesn’t matter whether `i` is `signed` or
`unsigned`.
* But sometimes it does…
```C
char x[32768];
for (int i = 0; i < sizeof(x); ++i) { // ?
// do something with x[i]
}
```
* If `i` is a signed int, then:
* `i` might be unable to represent `32768`
* The expression `i < sizeof(x)` is a signed-to-unsigned
comparison, which might provoke a complaint.
* You can avoid these problems by declaring `i` as `size_t`:
  ```c
  for (size_t i = 0; i < sizeof(x); ++i) { // better
  ```
* In C++, using `size_t` is OK here:
  ```c++
  vector<char> v;
  for (size_t i = 0; i < v.size(); ++i) { // OK
  // do something with v[i]
  }
  ```
  * But this is better:
  ```c++
  for (vector<char>::size_type i = 0; i < v.size(); ++i) {
  // do something with v[i]
  }
  ```
* It’s now widespread C++ practice to use `!= `rather than `>` here:
```c++
for (vector<char>::size_type i = 0; i != v.size(); ++i) {
// do something with v[i]
}
```
* Using `<` doesn’t work with all the different container types.
* Using `!=` does.

### container<T>::size_type
* All standard container class templates have a member `size_type`:
  - It’s an integer type that can represent the size of (the number
of elements in) a container.
  - It’s an unsigned type.
* All standard container class templates also have a member
function named `size`, declared as:
  ```c++
  size_type size() const;
  ```
### size_t and size_type
* `size_type` is to a container what `size_t` is to a built-in array.
  - They’re unsigned types.
* The `size` function is to a container what `sizeof` is to a built-in
array.
  - They yield unsigned results.
* Using unsigned types to represent sizes is a common C and C++
practice.
* For any C++ container type `C`, use `C::size_typeas` the type of an
object, parameter or return type representing the number of
container elements.
* In C++, you may be tempted to use `auto` here:
```c++
vector<char> v;
for (auto i = 0; i != v.size(); ++i) { // not OK
// do something with v[i]
}
```
* The auto type-specifier declares `i` to have the type of its
initializer, `0`.
* But `0` is a [signed] int, which, as explained earlier, mioht be
problematic.

### Counting Down
* If asked to write a loop that iterates from n-1 down to 0, most of
us would write something like:
```c
for (i = n - 1; i >= 0; --i)
// do something with i
```
* Loops in this style don’t work when `i` is `size_t`, or any other
unsigned integer.
* The loop runs forever because the condition `i >= 0` is always
true.
* Using `!= `produces different erroneous behavior.
* The Google C++ Style Guide online discourages using unsigned
integers for loops that count down to zero.
* But what signed type should you use in this loop?
  ```c
  for (i = n - 1; i >= 0; --i)
  // do something with i
  ```
* Google’s ouide doesn’t say.
* As noted previously, using `int` might not adapt well to different
target platforms.
* **The optimal choice might be `ptrdiff_t`**  :sparkling_heart:
