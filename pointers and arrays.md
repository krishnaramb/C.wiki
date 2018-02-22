### Pointers

* **A pointer is a variable** that contains the address of a variable.
* the unary operator & gives the address of an obj
* `p=&c;` assigns the address of c to the variable p, and p is said to "point to" c.
* **The & operator only applies to objs in memory: variables and array elements. It cannot be applied to expressions, constants or register varaibles.**
* The unary operator * and & bind more tightly than arithmetic operators, so the assignment `y = *ip+1` takes whatever ip points at, adds 1, and assigns the result to y, while `*ip += 1`increments what ip points to, as do `++*ip` and `(*ip)++`.
* The parentheses are necessary in this last example; without them, the expression would increment `ip` instead of what it points to, **because unary operators like * and ++ associate right to left**. :punch: Refer the [Precedence order](#precedence-order).

* since pointers are variables, they can be used **without dereferencing**. For example, if `iq` is another pointer to int, `iq = ip` copies the contents of `ip` into `iq`, thus making `iq` point to whatever `ip` pointed to.


### Pointers and Arrays
* In C, there is a strong relationship between pointers and arrays, strong enough that pointers and arrays should be discussed simultaneously
* `int a[10];` defines an array of size 10, that is, a block of 10 consecutive objects named `a[0], a[1], ...,a[9]`
* If `pa` is a pointer to an integer, declared as
`int *pa;` then the assignment `pa = &a[0];` sets `pa` to point to element zero of a; that is, `pa` contains the address of `a[0].`
* Now the assignment `x = *pa;` will copy the contents of `a[0]` into `x`.
* If pa points to a particular element of an array, then by definition `pa+1` points to the next element, `pa+i` points `i`elements after `pa`, and `pa-i` points `i` elements before. Thus, if `pa` points to `a[0]`, `*(pa+1)`
refers to the contents of `a[1]`, `pa+i` is the address of `a[i]`, and `*(pa+i)`is the contents of `a[i]`.
![pointers](images/2_pointers.PNG)

* **By definition, the value of a variable or expression of type array is the address of element zero of the array**
* after the assignment `pa = &a[0];` `pa` and `a` have identical values. Since the name of an array is `a` synonym for the location of the initial element, the assignment `pa=&a[0]` can also be written as
`pa = a;`
* a reference to `a[i] `can also be written as `*(a+i)`
* `&a[i]` and `a+i` are also identical: `a+i `is the address of the i-th element beyond `a`
* if `pa `is a pointer, expressions might use it with a subscript; `pa[i]` is identical to `*(pa+i)`. In short, an array-and-index expression is equivalent to one written as a pointer and offset.

* **There is one difference between an array name and a pointer that must be kept in mind. A pointer is a variable so` pa =a`  and `pa++` are legal. But an array name is not a variable; constructions like `a =pa` and `a++` are illegal.** :boom: :punch:

* When an **array name** is passed to a function, **what is passed is the location of the initial element**. Within the called function, this argument is a **local variable**, **and so an array name parameter is a pointer**, that is, a variable containing an address.:star:

  ```C
  /* strlen: return length of string s */
  int strlen(char *s)
  {
      int n;
      for (n = 0; *s != '\0', s++)
          n++;
          return n;
      }
  ```
* Since `s` is a pointer, incrementing it is perfectly legal; `s++` has no effect on the character string in the function that called `strlen`, but merely increments strlen's private copy of the pointer. That means that calls like

  ```C
  strlen("hello, world"); /* string constant */
  strlen(array); /* char array[100]; */
  strlen(ptr); /* char *ptr; */
  ```
  all work.

* As formal parameters in a function definition, `char s[];` and `char *s;` **are equivalent** :punch:. we prefer the latter because it says more explicitly that the variable is a pointer.

* When an array name is passed to a function, the function can at its convenience believe that it has been handed either an array or a pointer, and manipulate it accordingly. It can even use both notations if it seems appropriate and clear.

* It is possible to pass part of an array to a function, by passing a pointer to the beginning of the subarray. For example, if `a` is an array, `f(&a[2])` and `f(a+2)` both pass to the function f the address of the subarray that starts at a[2].

* Within `f`, the parameter declaration can read
`f(int arr[]) { ... }`
or
`f(int *arr) { ... }`.
So as far as `f` is concerned, the fact that the parameter refers to part of a larger array is of no consequence.

* If one is sure that the elements exist, it is also possible to index backwards in an array; `p[-1], p[-2]`, and so on are syntactically legal, and refer to the elements that immediately precede `p[0]`.

### Address arithmetic

* If p is a pointer to some element of an array, then p++ increments p to point to the next element, and p+=i increments it to point i elements beyond where it currently does.

* note that `alloc(n)` will allocate space from **stack** as opposed to malloc which allocates from heap. `afree(p)` releases the storage thus aquired.:punch:
* **Pointers and integers are not interchangeable**. Zero is the sole exception
* The constant zero may be assigned to a pointer, and a pointer may be compared with the constant zero
* The symbolic constant **NULL** is often used in place of zero, as a mnemonic to indicate more clearly that this is a special value for a pointer. NULL is defined in **stdio.h**.

* `p < q`
is true if `p` points to an earlier element of the array than `q` does. Any pointer can be meaningfully compared for equality or inequality with zero. But the behavior is undefined for arithmetic or comparisons with pointers that do not point to members of the same array. (There is one exception: the address of the first element past the end of an array can be used in pointer arithmetic.)


* `p + n`
means the address of the n-th object beyond the one p currently points to. This is true regardless of the kind of object p points to; n is scaled according to the size of the objects p points to, which is determined by the declaration of p. If an `int` is four bytes, for example, the `int` will be scaled by four.

* Pointer subtraction is also valid: if p and q point to elements of the same array, and `p<q`, then `q-p+1` is the number of elements from p to q inclusive. example
  ```C
  /* strlen: return length of string s */
  int strlen(char *s)
  {
      char *p = s;
      while (*p != '\0')
          p++;
      return p - s;
  }
  ```

* **The valid pointer operations are assignment of pointers of the same type, adding or subtracting a pointer and an integer, subtracting or comparing two pointers to members of the same array, and assigning or comparing to zero**. :punch: :boom:

* **All other pointer arithmetic is illegal**. It is not legal to add two pointers, or to multiply or divide or shift or mask them, or to add `float` or `double` to them, or even, except for `void *`, to assign a pointer of one type to a pointer of another type without a cast. :punch:


### Character Pointers and Functions

* A _string constant_, written as
"`I am a string`"
is an array of characters. In the internal representation, the array is terminated with the null character '`\0`' so that programs can find the end.

* The length in storage is thus one more than the number of characters between the double quotes.
* Perhaps the most common occurrence of string constants is as arguments to functions, as in `printf("hello, world\n");`


* When a character string like this appears in a program, access to it is through a character pointer; `printf` receives a pointer to the beginning of the character array. That is, **a string constant is accessed by a pointer to its first element**.:punch:

* If pmessage is declared as `char *pmessage;` then the statement `pmessage = "now is the time";` assigns to `pmessage` a pointer to the character array. This is **not** a string copy; only pointers are involved. C does not provide any operators for processing an entire string of characters as a unit.

* **There is an important difference between these definitions:**  

  ```C
  char amessage[] = "now is the time"; /* an array */
  char *pmessage = "now is the time"; /* a pointer */
  ```
* `amessage` is an array, just big enough to hold the sequence of characters and `'\0'` that initializes it. **Individual characters within the array may be changed** but `amessage` will **always refer to the same storage**. :punch:

* On the other hand, `pmessage` is a pointer, **initialized to point to a string constant**; **the pointer may subsequently be modified to point elsewhere**, **but the result is undefined if you try to modify the string contents.** :punch: :punch:

  ![array vs pointers](images/3_array_vs_pointer.PNG)

  ```C
  /* strcpy: copy t to s; array subscript version */
  void strcpy(char *s, char *t)
  {
      int i;
      i = 0;
      while ((s[i] = t[i]) != '\0')
          i++;
  }
  ```
  For contrast, here is a version of strcpy with pointers:

  ```C
  /* strcpy: copy t to s; pointer version */
  void strcpy(char *s, char *t)
  {
      int i;
      i = 0;
      while ((*s = *t) != '\0') {
          s++;
          t++;
      }
  }
  ```
  Because arguments are passed by value, `strcpy` can use the parameters `s` and `t` in any way it pleases. Here they are conveniently initialized pointers, which are marched along the arrays a character at a time, until the `'\0'` that terminates t has been copied into `s`.

  In practice, `strcpy` would not be written as we showed it above. Experienced C programmers would prefer

  ```C
  /* strcpy: copy t to s; pointer version 2 */
  void strcpy(char *s, char *t)
  {
      while ((*s++ = *t++) != '\0')
      ;
  }
  ```

  This moves the increment of `s` and `t` into the test part of the loop. The value of `*t++` is the character that `t` pointed to before `t` was incremented; the postfix `++` doesn't change `t` until after this character has been fetched. In the same way, the character is stored into the old `s` position before `s` is incremented. This character is also the value that is compared against `'\0'` to control the loop. The net effect is that characters are copied from `t` to `s`, up and including the terminating `'\0'`.

  As the final abbreviation, observe that a comparison against `'\0'` is redundant, since the question is merely whether the expression is zero. So the function would likely be written as

  ```C
  /* strcpy: copy t to s; pointer version 3 */
  void strcpy(char *s, char *t)
  {
      while (*s++ = *t++)
      ;
  }
  ```
  The second routine that we will examine is strcmp(s,t), which compares the character strings s and t, and returns negative, zero or positive if s is lexicographically less than, equal to, or greater than t. The value is obtained by subtracting the characters at the first position where s and t disagree.

  ```C
  /* strcmp: return <0 if s<t, 0 if s==t, >0 if s>t */
  int strcmp(char *s, char *t)
  {
      int i;
      for (i = 0; s[i] == t[i]; i++)
          if (s[i] == '\0')
              return 0;
      return s[i] - t[i];
  }
  ```
  The pointer version of strcmp:
  ```
  /* strcmp: return <0 if s<t, 0 if s==t, >0 if s>t */
  int strcmp(char *s, char *t)
  {
      for ( ; *s == *t; s++, t++)
          if (*s == '\0')
              return 0;
      return *s - *t;
  }
  ```
  Since `++` and `--` are either prefix or postfix operators, other combinations of `*` and `++` and `--` occur, although less frequently. For example,
  ```C
  *--p
  ```
  decrements `p` before fetching the character that `p` points to. In fact, the pair of expressions

  ```C
  //IMP thing to remember
  *p++ = val; /* push val onto stack */
  val = *--p; /* pop top of stack into val */
  ```


### Pointers to Functions
* In C, a function itself is not a variable, but it is possible to define pointers to functions, which can be assigned, placed in arrays, passed to functions, returned by functions, and so on.

  ```C
  #include <stdio.h>
  #include <string.h>
  #define MAXLINES 5000 /* max #lines to be sorted */
  char *lineptr[MAXLINES]; /* pointers to text lines */
  int readlines(char *lineptr[], int nlines);
  void writelines(char *lineptr[], int nlines);
  void qsort(void *lineptr[], int left, int right,int (*comp)(void *, void *));
  int numcmp(char *, char *);

  /* sort input lines */
  main(int argc, char *argv[])
  {
      int nlines; /* number of input lines read */
      int numeric = 0; /* 1 if numeric sort */
      if (argc > 1 && strcmp(argv[1], "-n") == 0)
          numeric = 1;
      if ((nlines = readlines(lineptr, MAXLINES)) >= 0) {
          qsort((void**) lineptr, 0, nlines-1, (int (*)(void*,void*))(numeric ? numcmp : strcmp));
          writelines(lineptr, nlines);

          return 0;
      } else {
          printf("input too big to sort\n");
          return 1;
      }
  }
  ```
  In the call to `qsort`, `strcmp` and `numcmp` are addresses of functions. Since they are known to be functions, the `&` is not necessary, in the same way that it is not needed before an array name.

* We have written `qsort` so it can process any data type, not just character strings. As indicated by the function prototype, `qsort` expects an array of pointers, two integers, and a function with two pointer arguments.

* The generic pointer type `void *` is used for the pointer arguments. Any pointer can be **cast** to `void *` and back again without loss of information, so we can call `qsort` by casting arguments to `void *`. The elaborate cast of the function argument casts the arguments of the comparison function. These will generally have no effect on actual representation, but assure the compiler that all is well.

  ```C
  /* qsort: sort v[left]...v[right] into increasing order */
  void qsort(void *v[], int left, int right,int (*comp)(void *, void *))
  {
      int i, last;
      void swap(void *v[], int, int);

      if (left >= right) /* do nothing if array contains */
          return; /* fewer than two elements */
      swap(v, left, (left + right)/2);
      last = left;
      for (i = left+1; i <= right; i++)
          if ((*comp)(v[i], v[left]) < 0)
              swap(v, ++last, i);
      swap(v, left, last);
      qsort(v, left, last-1, comp);
      qsort(v, last+1, right, comp);
  }
  ```


* **The declarations should be studied with some care**. The fourth parameter of `qsort` is `int (*comp)(void *, void *)`, which says that `comp` is a pointer to a function that has two `void *` arguments and returns an `int`.

* The use of comp in the line `if ((*comp)(v[i], v[left]) < 0)`
is consistent with the declaration: `comp` is a pointer to a function, `*comp` is the function, and
`(*comp)(v[i], v[left])` is the call to it. The parentheses are needed so the components are correctly associated; without them,
  ```C
  int *comp(void *, void *) /* WRONG */
  ```
  says that `comp` is a function returning a pointer to an `int`, which is very different.

  Here is `numcmp`, which compares two strings on a leading numeric value, computed by calling `atof`:
  ```C
  #include <stdlib.h>
  /* numcmp: compare s1 and s2 numerically */
  int numcmp(char *s1, char *s2)
  {
      double v1, v2;
      v1 = atof(s1);
      v2 = atof(s2);
      if (v1 < v2)
          return -1;
      else if (v1 > v2)
          return 1;
      else
          return 0;
  }
  ```
  The `swap` function, which exchanges two pointers, is identical to what we presented earlier in the chapter, except that the declarations are changed to `void *`.
  ```C
  void swap(void *v[], int i, int j;)
  {
      void *temp;
      temp = v[i];
      v[i] = v[j];
      v[j] = temp;
  }
  ```

### Functions as pointers
* Function code is stored in memory
* Start of the function code or the address of a function is a “**function pointer**”
*  Function pointer is “different” from other pointers since you do not allocate or deallocate memory with them
*  **Function pointers can be passed as arguments to other functions or return from functions** :punch::hibiscus:

* **Why use function pointers?**:heartpulse:
  1. Efficiency
  2. Elegance
  3. Runtime binding<br>
  Determine sorting function based on type of data at run time<br>
   Eg: insertion sort for smaller data sets (n <100)<br>
   Eg: Quicksort for large data sets ( n > 100000)<br>
   Other sorting algorithms based on type of data set<br>
  4. It is used to realize _late-binding_  
  **Late binding refers to deciding the proper function during runtime instead of compile time**
  5.  A function can take many types of
arguments including the **address of another function**. **This can be an extremely elegant way to bind a function to a specific algorithm at runtime** :heartpulse:
  6. For example, let us assume that
  we plan to use a sorting algorithm in one of our functions. At the compile time, we are
  not sure which sorting algorithm to use since we may not know the size of the data set n.
  For example, if n < 100 we may use something like insertion sort, or if n is large, then
  we may decide to use something like quicksort. **C provides an interesting way to achieve
  this by allowing the programmer to decide the algorithm at runtime.**

### Generic Functions
* One of the major benefits of a function pointer is that it can be passed to another function as one of the arguments. This can be quite useful when we try to write generic functions.


### structures





### Void pointers
* C does not allow us to declare and use void variables.
* void can be used only as return type or parameter of a function
* C allows void pointers

* **What are some scenarios where you want to pass void pointers?**:boom:


* **void pointers can be used to point to any data type** :punch:
  ```C
    int x; void∗ p=&x; /∗points to int ∗/
    float f ;void∗ p=&f; /∗points to float ∗/
  ```

* void pointers cannot be **dereferenced**. The pointers should always be **cast** before dereferencing. :punch:
  ```C
  void∗ p; printf ("%d",∗p); /∗ invalid ∗/
  void∗ p; int ∗px=(int∗)p; printf ("%d",∗px); /∗valid ∗/
  ```
### Precedence Order
![Precedence-order](images/precedence_table.PNG)  
References

1. very imp notes, pls go through them. It has exercise where you need to find the bug
[http://www.cs.cmu.edu/~ab/15-123S11/AnnotatedNotes/](http://www.cs.cmu.edu/~ab/15-123S11/AnnotatedNotes/)

2. void pointers [https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/MIT6_087IAP10_lec08.pdf](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/MIT6_087IAP10_lec08.pdf)

3. function pointers [http://www.cs.cmu.edu/~guna/15-123S11/Lectures/Lecture14.pdf](http://www.cs.cmu.edu/~guna/15-123S11/Lectures/Lecture14.pdf)

4. another bulk of materials similar to 1 might be from same prof [http://www.cs.cmu.edu/~guna/15-123S11/Lectures/](http://www.cs.cmu.edu/~guna/15-123S11/Lectures/)

5. visit the page same as 1,4. But for more recitation and hw problems. [http://www.cs.cmu.edu/~guna/15-123S11/](http://www.cs.cmu.edu/~guna/15-123S11/)
