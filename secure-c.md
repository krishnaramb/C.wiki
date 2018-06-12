## Secure-c ( a better way of programming in C)

## contents:
  1.  [Spot the defect](#spot-the-defect)
  2.  [References](#references)
  3. [What is buffer overflow?](#what-is-buffer-overflow)
  4. [Stack based buffer buffer over flow](#stack-based-buffer-buffer-over-flow)
  5. [How can they buffer overflow be prevented?](#stack-based-buffer-buffer-over-flow)
  6. [const-questions](#const-revisited-apply-the-same-right-left-rule)
  6. [References](#references)





## Spot the defect
```C++
//program: 1
char * copy(size_t n, const char *a){
  if (n == 0) return NULL;
  char *p = (char *)malloc(n);
  if (p == NULL) return NULL;
  for (int i = 0; i < n; ++i) p[i] = *a++;
  return p;
}

```
program: 1 typically is a copy of a string in the heap. Bacially, you need to have the size of the array as an argument because any array that you pass to a function decays to pointer to the first element.

The correct and proper way to specify size in c and c++ is, using a `size_t`.
`size_t` is the unsigned type that corresponds to the size of address space, so in the 32 bit architecture, it will be 32 bit unsigned and in the 64 bit architecture, it will be 64 bit unsigned.

Most people do mistake is, they do declare `int`.

Suppose the architecture is 32 bit. Then `int` will be 32 bit signed type and `size_t` will be 32 bit unsigned type. So int has roughly half the range that size_t.
>  Note that during comparison,  `i` will reach the most positive value, but still be less than `n `because it gets converted to `unsigned` type for the comparison and then typically it wraps around and it become the most negative value and so its still less than `n` and so its keep on going but at the same time, this negative `i` now gonna be used to index  this array and then you gonna start writing to the very random place in memory for a very long time and this is the **buffer overflow**.

```C
//program: 2
void function(char *input){
  char str[80];
  strcpy(str,input);
}
int main(int argc, char **argv){
  function(argv[1]);
}
```

```C
//program: 3
void clear (int array[]){
  for (size_t i = 0; i < sizeof(array) / sizeof(array[0]); ++i){
    array[i] = 0;
  }
}
void dowork(void){
  int dis[12];
  clear(dis);
  /* ... */
}
```

## What is buffer overflow?
* writing beyond the bounds of an array
* overwriting information stored behind the arrays
* Array can be accessed via an index or through a pointer. Both of these can cause buffer overflow

## How do they (buffer overflow) occur?
* By using an unsafe copy function (eg. `strcpy`). `strcpy` is the strainght copy fucntion where they don't check size
* By looping over an array using an index which may be too high.
* Through 'integer' error


## How can they buffer overflow be prevented?
* Using copy functions which allow the programmer to specify the maximum size of copy (eg. `strncpy` or `strlcpy`)
* Checking index values
* Better checks on integer


## Stack based buffer buffer over flow
* stack is used at run time to manage the use of functions
* For every function call, a new record is created
  * that record contains return address: where execution should resume when the function is done
  * contains arguments passed to the functions
  * contains local variables for that function
* If an attacker can overflow a local variable he can find interesting location of function return address, where he can inject his code.


## String Handling
The problem is that C strings are not
high-level data types; they are arrays of characters. The major consequence of this
non-abstraction is that the language does not manage the length of strings; you have
to do it yourself. The only time C ever cares about the length of a string is in the standard
library, and the length is not related to the allocated size at all—instead, it is
delimited by a 0-valued (NULL) byte. Needless to say, this can be extremely error-prone.

One of the simplest examples is the ANSI C standard library function, `gets( )`:
```C
char *gets(char *str);
```
This function reads data from the standard input device into the memory pointed to
by `str` until there is a newline or until the end of file is reached. It then returns a
pointer to the buffer. In addition, the function NULL-terminates the buffer.

If the buffer in question is a local variable or otherwise lives on the program stack,
then the attacker can often force the program to execute arbitrary code by overwriting
important data on the stack. This is called a **stack-smashing** attack. Even when the buffer is heap-allocated (that is, it is allocated with `malloc()` or `new()`, a buffer
overflow can be security-critical if an attacker can write over critical data that happens
to be in nearby memory.

There are plenty of other places where it is easy to overflow strings. Pretty much any
time you perform an operation that writes to a “string,” there is room for a problem.
One famous example is` strcpy( )`:

```C
char *strcpy(char *dst, const char *src);
```
This function copies bytes from the address indicated by src into the buffer pointed
to by dst, up to and including the first `NULL` byte in src. Then it returns `dst`. No effort
is made to ensure that the dst buffer is big enough to hold the contents of the `src`
buffer. Because the language does not track allocated sizes, there is no way for the
function to do so.

To help alleviate the problems with functions like `strcpy() `that have no way of
determining whether the destination buffer is big enough to hold the result from
their respective operations, there are also functions like `strncpy()`:
```C
char *strncpy(char *dst, const char *src, size_t len);
```
The `strncpy() `function is certainly an improvement over `strcpy()`, but there are still
problems with it. Most notably, if the source buffer contains more data than the limit
imposed by the `len` argument, the destination buffer will not be `NULL`-terminated.
This means the programmer must ensure the destination buffer is `NULL`-terminated.
Unfortunately, the programmer often forgets to do so; there are two reasons for this failure:
* It’s an additional step for what should be a simple operation.
* Many programmers do not realize that the destination buffer may not be `NULL`-terminated. Certainly, we recommend using `strncpy()` over using
`strcpy()`; however, there are better solutions.

OpenBSD 2.4 introduced two new functions, `strlcpy()` and `strlcat()`, that are consistent
in their behavior, and they provide an indication back to the caller of how
much space in the destination buffer would be required to successfully complete their
respective operations without truncating the results. For both functions, the length
limit indicates the maximum size of the destination buffer, and the destination buffer
is always `NULL`-terminated, even if the destination buffer must be truncated.

### spot the defect in the following code(Internal)
```C
uint32_t size = atol (argv[1]);
buf = malloc (size);
for (i = 0; i < size; i++)
 buf[i] = getchar();
buf[size] = '\0';
```
### why the following program will produce warning as indicated(Peter Van Der pg22)
```C
foo (const char **p) {..}
main (int argc, char **argv)
{
  foo(argv);
}
```
while compiling the above program, notice compliler will issue warning  
_line 5: warning: argument is incompatible with prototype_  
**Soln:**  
argument `char *s` matches parameter `const char *p `
This is seen throughout all the library functions. So doesn't argument `char ** argv` match parameter `const char **p`? The answer is **NO**.

### Const-revisited (Apply the same right-left rule)

* **Consider the following program**
```c
//prog A:
const int A = 3; //A is const int (A can't be left uninitialized)
int B = 4; //B is int
```
```c
//prog B:
int * ptr0; // ptr0 is the pointer to an int
const int * prt1; //ptr1 is the pointer to the const int
int * const ptr2; // ptr2 is the const pointer to int
const int * const ptr3;//ptr2 is const pointer to const int
```

  As we know const variables should always be initialized so, prog B becomes B'

  ```c
  //prog:B'
  const int * prt1; //ptr1 doesn't need to be initialized
  int * const ptr2 = some address;  //needs to be initialized
  const int * const ptr3 = some address; //needs to  be initialized

  ```
  Confirm if the following is true or false  
   - [x] `ptr1 = &A` //qualifier of both A and ptr1 matches so its valid
   - [x] `ptr2 = &B` //assigning no qualifier with something with qualifier which is valid. Same as we have `char *strcpy(char *dest, const char * source`)
   - [ ] `int * const ptr2 = &A;`// invalid (ptr2 is the const pointer to unqualified int)
   - [x] `int *const ptr2  = &B;`// valid (both B and ptr2 refer to unqualified int)
   - [x] `const int * const ptr3 = &A` //valid
   - [x] `const int * const ptr3 = &B` //valid

* For the following declaration, state the statement followed are true or false.
```C
char ** cptr1;
const const ** cptr2;
char * cp;
const char *cpp;
```
- [x] `cpp = cp; `//valid, assignment from unqualifeid to qualified type
- [ ] `cp = cpp;`// invalid, assigment from qualified to unqualified type
- [ ] `cptr1 = cptr2;` // invalid, cptr1 and cptr2 are both the pointer to unqualified types and these unqualified types are not same
- [ ] `cptr2 = cptr1;` //invalid

### Common String Manipulation Errors
* Programming with C-style strings, in C or C++,
is error prone.
  - Common errors include
  - Unbounded string copies
  - Null-termination errors
  - Truncation
  - Improper data sanitization
* Unbounded String Copies
  - Occur when data is copied from a unbounded
source to a fixed length character array
  ```c
    void main(void) {
      char Password[80];
      puts("Enter 8 character password:");
      gets(Password);
    ...
    }
  ```
* Copying and Concatenation
* It is easy to make errors when copying and
concatenating strings because standard functions do
not know the size of the destination buffer
```c
  int main(int argc, char *argv[]) {
  char name[2048];
  strcpy(name, argv[1]);
  strcat(name, " = ");
  strcat(name, argv[2]);
  ...
}
```

* C++ Unbounded Copy
  - Inputting more than 11 characters into following the
C++ program results in an out-of-bounds write:
    ```c
    #include <iostream.h>
    int main() {
      char buf[12];
      cin >> buf;
      cout << "echo: " << buf << endl;
    }
    ```
* Simple Solution
  ```c
  #include <iostream.h>
  int main() {
    char buf[12];
  /* The extraction operation can be limited
      to a specified number of characters if
      ios_base::width is set to a
      value > 0 */
    cin.width(12);
  /*  After a call to the extraction
  operation the value of the
  width field is reset to 0*/
    cin >> buf;
    cout << "echo: " << buf << endl;
  }
  ```
* Null-Termination Errors
  - Another common problem with C-style strings is a
failure to properly null terminate  
  ```c
  int main(int argc, char* argv[]) {
  char a[16];
  char b[16];
  char c[32];


  /*Neither a[] nor b[] are properly terminated*/
  strncpy(a, "0123456789abcdef", sizeof(a));
  strncpy(b, "0123456789abcdef", sizeof(b));
  strncpy(c, a, sizeof(c));
  }
  ```

* The `strncpy` function
  ```c
  char *strncpy(char * restrict s1,
  const char * restrict s2,
  size_t n);
  ```
* `strncpy` copies not more than `n` characters (characters that
follow a null character are not copied) from the array
pointed to by `s2` to the array pointed to by `s1`)
* **Thus, if there is no `null` character in the first `n` characters of the
array pointed to by `s2`, the result will not be null-terminated.** :revolving_hearts:

* String Truncation
- Functions that restrict the number of bytes are
often recommended to mitigate against buffer
overflow vulnerabilities
  - strncpy() instead of strcpy()
  - fgets() instead of gets()
  - snprintf() instead of sprintf()
* Strings that exceed the specified limits are
truncated
* Truncation results in a loss of data, and in some
cases, to software vulnerabilities

* Write Outside Array Bounds
```c
/*Because C-style strings are character arrays, it is possible to perform an
insecure string operation without invoking a function*/
int main(int argc, char *argv[]) {
  int i = 0;
  char buff[128];
  char *arg1 = argv[1];
  while (arg1[i] != '\0' ) {
  buff[i] = arg1[i];
  i++;
  }
  buff[i] = '\0';
  printf("buff = %s\n", buff);
}
```
### Integer Security
* Integers represent a growing and underestimated
source of vulnerabilities in C and C++ programs.
* A software vulnerability may result when a program
evaluates an integer to an unexpected value.

```c
#example 1:
int main(int argc, char *argv[]) {
  unsigned short int total;
  total=strlen(argv[1])+ //Combined string lengths can exceed capacity of unsigned
                         //short int
          strlen(argv[2])+1;
  char *buff = (char *)malloc(total);//malloc() allocates a buffer that is too small to
                                     //hold the arguments resulting in a buffer overflow.
  strcpy(buff, argv[1]);
  strcat(buff, argv[2]);
}
```
### Signed and Unsigned Types
* Integers in C and C++ are either signed or
unsigned.
* For each signed type there is an equivalent
unsigned type.
* Signed integers are used to represent positive
and negative values.
![single link list](images/Integer_range.PNG)

* Integer operations can resolve to unexpected
values as a result of an
  - overflows
  - truncation
  - sign error
* **An integer overflow occurs when an integer is
increased beyond its maximum value or
decreased beyond its minimum value**.
* when `1` is added to the largest possible value it will wrap around to the smallest possible values
* when `1` is subtracted to the smallest possible value, it will wrap around to the largest possible value
* `INT_MAX +1` gives you `INT_MIN` :revolving_hearts:
* `INT_MIN -1` gives you `INT_MAX`
* `UINT_MAX +1` gives you `0`

* Overflow Example
  ```c
  //Overflow Examples
  int i;
  unsigned int j;
  i = INT_MAX; // 2,147,483,647
  i++;
  printf("i = %d\n", i);//i=-2,147,483,648
  j = UINT_MAX; // 4,294,967,295;
  j++;
  printf("j = %u\n", j);//j = 0
  ```
* Truncation errors occur when
  - an integer is converted to a smaller integer
type
  - the value of the original integer is outside the
range of the smaller type
* **Low-order bits of the original value are
preserved and the high-order bits are lost.**
* Truncation Error Example
  ```c
  char cresult, c1, c2, c3;
  c1 = 100;
  c2 = 90;
  cresult = c1 + c2;
  /* Adding c1 and c2 exceeds the max size of signed char (+127)

  Truncation occurs when the value is assigned to a type that is too small
  to represent the resulting value

  Integers smaller than int are promoted to int or unsigned int before being
  operated on*/
  ```
  ```c
  unsigned short int u = 32768;//USHRT_MAX = 65535
  short int i;//SHRT_MAX = 32767
  i = u;
  printf("i = %d\n", i);//i=-32768
  u = 65535;
  i = u;
  printf("i = %d\n", i);//i = -1
  ```
* When an unsigned value is converted to a
signed value of the same length
  - bit pattern is preserved
  - the high-order bit becomes a sign bit
* Values above the maximum value for the
signed integer type are converted to negative
numbers.
  ```c
  int i = -3;
  unsigned short u;
  u = i;
  printf("u = %hu\n", u);//u = 65533
  ```

## References
1. [https://www.youtube.com/watch?v=tVG8e_Dneag](https://www.youtube.com/watch?v=tVG8e_Dneag)
2. [https://www.youtube.com/watch?v=1ew0GvB3NpE](https://www.youtube.com/watch?v=1ew0GvB3NpE)
3. [Hacker Course Buffer Overflow - A Practical Example (with Exploit)](https://www.youtube.com/watch?v=aEZKGW_VTd4)
4. [Secure programming for C and C++, Messier M,Viega J]()
5. [Expert C programming  Deep C secrets- Peter Van der Linden]()
