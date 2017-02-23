### Pointers

* A pointer is a variable that contains the address of a variable.
* the unary operator & gives the address of an obj
* `p=&c;` assigns the address of c to the variable p, and p is said to "point to" c.
* **The & operator only applies to objs in memory: variables and array elements. It cannot be applied to expressions, constants or register varaibles.**
* The unary operator * and & bind more tightly than arithmetic operators, so the assignment `y = *ip+1` takes whatever ip points at, adds 1, and assigns the result to y, while `*ip += 1`increments what ip points to, as do `++*ip` and `(*ip)++`.
* The parentheses are necessary in this last example; without them, the expression would increment `ip` instead of what it points to, **because unary operators like * and ++ associate right to left**.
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

* By definition, the value of a variable or expression of type array is the address of element zero of the array
* after the assignment `pa = &a[0];` `pa` and `a` have identical values. Since the name of an array is `a` synonym for the location of the initial element, the assignment `pa=&a[0]` can also be written as
`pa = a;`
* a reference to `a[i] `can also be written as `*(a+i)`
* `&a[i]` and `a+i` are also identical: `a+i `is the address of the i-th element beyond `a`
* if `pa `is a pointer, expressions might use it with a subscript; `pa[i]` is identical to `*(pa+i)`. In short, an array-and-index expression is equivalent to one written as a pointer and offset.

* **There is one difference between an array name and a pointer that must be kept in mind. A pointer is a variable so` pa =a`  and `pa++` are legal. But an array name is not a variable; constructions like `a =pa` and `a++` are illegal.** :boom: :punch:

* When an array name is passed to a function, what is passed is the location of the initial element. Within the called function, this argument is a local variable, and so an array name parameter is a pointer, that is, a variable containing an address.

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

* As formal parameters in a function definition, `char s[];` and `char *s;` are equivalent. we prefer the latter because it says more explicitly that the variable is a pointer.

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

* note that alloc(n) will allocate space from stack as opposed to malloc which allocates from heap. afree(p) releases the storage thus aquired.
* Pointers and integers are not interchangeable. Zero is the sole exception
* The constant zero may be assigned to a pointer, and a pointer may be compared with the constant zero
* The symbolic constant NULL is often used in place of zero, as a mnemonic to indicate more clearly that this is a special value for a pointer. NULL is defined in <stdio.h>.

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

* The valid pointer operations are assignment of pointers of the same type, adding or subtracting a pointer and an integer, subtracting or comparing two pointers to members of the same array, and assigning or comparing to zero.

* All other pointer arithmetic is illegal. It is not legal to add two pointers, or to multiply or divide or shift or mask them, or to add `float` or `double` to them, or even, except for `void *`, to assign a pointer of one type to a pointer of another type without a cast.


### Character Pointers and Functions

* A _string constant_, written as
"`I am a string`"
is an array of characters. In the internal representation, the array is terminated with the null character '`\0`' so that programs can find the end.

* The length in storage is thus one more than the number of characters between the double quotes.
* Perhaps the most common occurrence of string constants is as arguments to functions, as in `printf("hello, world\n");`

* When a character string like this appears in a program, access to it is through a character pointer;


References

1. very imp notes, pls go through them. It has exercise where you need to find the bug
[http://www.cs.cmu.edu/~ab/15-123S11/AnnotatedNotes/](http://www.cs.cmu.edu/~ab/15-123S11/AnnotatedNotes/)

2. void pointers [https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/MIT6_087IAP10_lec08.pdf](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-087-practical-programming-in-c-january-iap-2010/lecture-notes/MIT6_087IAP10_lec08.pdf)

3. function pointers [http://www.cs.cmu.edu/~guna/15-123S11/Lectures/Lecture14.pdf](http://www.cs.cmu.edu/~guna/15-123S11/Lectures/Lecture14.pdf)

4. another bulk of materials similar to 1 might be from same prof [http://www.cs.cmu.edu/~guna/15-123S11/Lectures/](http://www.cs.cmu.edu/~guna/15-123S11/Lectures/)

5. visit the page same as 1,4. But for more recitation and hw problems. [http://www.cs.cmu.edu/~guna/15-123S11/](http://www.cs.cmu.edu/~guna/15-123S11/)
