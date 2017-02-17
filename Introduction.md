### pointers:

#### what is the output on each of the following?
```C
void process var ( int x ) {
    x = 5 ;
}
void fun () {
    int x = 3 ;
    process_var ( x ) ;
    printf ( ”%d\n” , x ) ;
    }
```

```C
/∗ Passi n g a pointer as an argument . ∗/
void process_var ( int ∗ xp ) {
    ∗xp = 5 ; /∗ The value o f xp . . . ∗/
}
void fun () {
    int x = 3 ;
    process_var(&x ) ; /∗ The address o f x . . . ∗/
    printf ( ”%d\n” , x ) ;
}
```
### Memeory Management
* C is an imperative language that is typically compiled and
requires manual memory management.
* We can think of stack and heap memory as an array.
* We access this memory using pointers.
* We use malloc and free to help us manage memory.
* The C compiler lays out memory corresponding to functions (arguments, variables) on the stack.
* C allows the programmer to allocate additional memory on
the heap

actions|stack|Heap
---|---|---
Memory is allocated|Upon entering function|With malloc
Memory is deallocated|Upon function return|With free
Addresses are assigned| Statically|Dynamically



[REF1](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-088-introduction-to-c-memory-management-and-c-object-oriented-programming-january-iap-2010/lecture-notes/MIT6_088IAP10_lec02.pdf)
