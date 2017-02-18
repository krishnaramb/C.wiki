### Contents
[pointers](#pointers)
[stack vs heap](stack-vs-heap)
[Managing memory](#Managing-memory)


### Pointers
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
### Stack vs Heap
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

### Managing-memory
#### Conceputually
Keep track of what memory belongs to your program, making sure
* all addresses you give to other functions are valid for those
functions and
* you deallocate memory you are not using while you still know about it.

#### While programming
* Use malloc to allocate memory on the heap if you will need it
after the current function returns.
* Use free to free pointers before you reassign them and lose
the pointer.


### Dynamic allocation and deallocation

#### Allocation
`malloc `is a C standard library function that finds a chunk of free
memory of the desired size and returns a pointer to it.
```C
int ∗ p = malloc ( sizeof ( int ) ) ;
```

#### Deallocation
`free` marks the memory associated with a specific address as no
longer in use. (It keeps track of how much memory was associated
with that address!)
```C
free ( p ) ;
```

### Asking for memory: arrays
How can we ask memroy for arrays?
* there are two ways-static and Dynamic

#### Statically allocated arrays
```C
int arr [ 5 ] ;
arr [ 1 ] = 6 ;
```
#### Dynamically allocated arrays

```C
int ∗ arr ;
arr = ma l l o c ( sizeof ( int ) ∗ 5) ;
arr [ 1 ] = 5 ;
```
#### Asking for memory: structs

#### Defining a struct
```C
struct pair {
    int first ;
    int second ;
} ;
```
#### Statically allocated structs
```C
struct pair p1 ;
p1 . f i r s t = 0 ; /∗ Note the ” . ” syntax . ∗/
```
#### Dynamically allocated structs
```C
struct pair ∗ pp = ma l l o c ( sizeof ( struct pair ) ) ;
(∗ pp ) . f i r s t = 2 ;
pp−>second = 3 ; /∗ Note the −> syntactic sugar . ∗/
```
### typedef
Importance of typedef. We can make our code clean.
```C
typedef s t r u c t pair p a i r t ;
pair t p ;
```

```C
typedef s t r u c t pair {
int first ;
int second ;
} pair t ;
```

### enum  :boom: (more will come later)
```C
enum ANSWER { yes , no , maybe } ;
```

```C
typedef enum BOOL { true = 0 , f a ls e = 1 } bool t ;
bool t b = tr u e ;
```
### Review: singly linked list

![single link list](images/1_singly_link_list.PNG)
* Made up of nodes.
*  Each node points to the next node.
*  We have a pointer to the head.
*  The last node points to nothing.

### Node structure
```C
struct node
int val ;
{
struct node ∗ next ;
} ;
typedef struct node node_t ;
```
**Below one is the good one. Always use like this way**. :punch: Now, `node_t` is a type.
```C
typedef struct node{
    int val ;
    struct node* next ;
} node_t ;
```
### Creating nodes on the heap

```C
/∗ Returns a new node with the givenvalue . ∗/
node_t*  make_node ( int val ) {
    /∗ Using malloc . ∗/
    node_t∗ new_node = malloc ( sizeof ( node_t ) ) ;
    new_node−>val = val ;
    new_node−>next = NULL ;
    return new_node ;
}
```

### Inserting at the head of a linked list
```C
node_t∗ insert_val ( int val , node_t ∗ cu_ head ) {
    node_t∗ new_node = make_node (val) ;
    new_node−>next = cur_head ;
    return new_node ;
}
```
**To think about. How would we insert in order?**:punch:

### Deleting a value (be more careful)
```C
node_t∗ delete_val ( int val , node_t∗ cur_head , int∗ succeeded ) {
    ∗succeeded = 0 ;
    if (cur_head == NULL) {
        return NULL ;
    } else if (cur_head−>val == val ) {
        node_t ∗ new_head = cur_head−>next ;
        free (cur_head) ;  //imp dont forget the free operation..
        ∗succeeded = 1 ;
        return new_head ;
    } else {
    }
}
```
**To think about. How could we have written this without
recursion? Why might we want to do it that way?**  :punch: :boom:



### Memory errors
#### How you can produce memory errors
* Program accesses memory it shouldn’t (not yet allocated, not
yet freed, past end of heap block, inaccessible parts of the
stack).
* Dangerous use of unitialized values.
*  Memory leaks.
* Bad frees.

#### Manifestations of memory errors
* Junk” values.
* Segmentation fault–program crashes.
* Valgrind: a memory profiling tool

### Tools for programming with memory (explore later if you have time)
* **GDB**: The GNU Project Debugger
* **Valgrind**: a memory profiling tool

## things to remember
* C functions require variables to be declared/assigned at the
top of functions.
*  You will need to have malloc allocate functions that are used
beyond the current function.(_when function returns, the memory is deallocated. In such case malloc might be helpful_)
* You will need to call **free** on a pointer you are done using
before you reassign the pointer.
*  Accessing memory at the **NULL** location will result in a
**segmentation fault**.
*  Accessing memory at an invalid location may or may not
result in a segmentation fault.






[REF1](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-088-introduction-to-c-memory-management-and-c-object-oriented-programming-january-iap-2010/lecture-notes/MIT6_088IAP10_lec02.pdf)
