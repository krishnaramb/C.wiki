## Secure-c ( a better way of programming in C)

## contents:
  1.  [Spot the defect](#spot-the-defect)
  2.  [References](#references)
  3. [What is buffer overflow?](#what-is-buffer-overflow)
  4. [Stack based buffer buffer over flow](#stack-based-buffer-buffer-over-flow)
  5. [How can they buffer overflow be prevented?](#stack-based-buffer-buffer-over-flow)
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
* By using an unsafe copy function (eg. `strcpy`). `strcpy` is the strainght copy fucntion whether they don't check size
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


## References
1. [https://www.youtube.com/watch?v=tVG8e_Dneag](https://www.youtube.com/watch?v=tVG8e_Dneag)
2. [https://www.youtube.com/watch?v=1ew0GvB3NpE](https://www.youtube.com/watch?v=1ew0GvB3NpE)
3. [Hacker Course Buffer Overflow - A Practical Example (with Exploit)](https://www.youtube.com/watch?v=aEZKGW_VTd4)
