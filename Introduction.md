### Contents
[strikers](#strikers)  
[what is a Byte](#what-is-a-byte--how-many-bits-are-there)  
[pointers](#pointers)  
[stack vs heap](#stack-vs-heap)  
[Managing memory](#managing-memory)    
[Function Prototyping](#function-prototyping)  
[functions and program structures](#functions-and-program-structures)  
[External variable](#external-variable)  
[Scope Rules](#scope-rules)  
[Static Variables](#static-variables)  
[Register Variables](#register-variables)  
[Block Structure](#block-structure)  
[Initialization](#initialization)  

[switch with enum]


### strikers
everything in C has a type. Macro also has a type
```c
#define A 3
#define B 4.5
//Here, typeof A is `int` and typeof B is `float`.
```




### what is a Byte ? How many bits are there?
The number of bits in a byte is not necessarily 8. Instead, a byte is more accurately defined in the C language standard as an **"addressable unit of data storage large enough to hold any member of the basic character set of the execution environment"**. Specifically, this means that the number of bits in a byte is dictated by and **is equal to the number of bits in type char**. While on the vast majority of implementations the number of bits in such an “addressable unit” is 8, there have been implementations in which this has not been true and has instead been 6 bits, 9 bits, or some other value. To maintain compatibility with all standards-conforming implementations the macro **CHAR_BIT** has been defined in standard header file **limits.h** (**climits** in C++) to represent the number of bits in a byte on the implementation hosting that file. The implication of this is that no portable program will ever assume any particular number of bits per byte but will instead use **CHAR_BIT** in code whenever the actual number is needed. This ensures that the code will remain valid even if moved to an implementation having a different number of bits per byte.

### How many bits are in an arbitrary data type?
The `sizeof` operator produces a count of the number of bytes of storage required to hold an object of the data type of its operand. Except for type `char`, however, not all of the bits used for the storage of an object are necessarily used to represent its value. Instead, some bits may simply be unused **“padding”** needed only to enforce **memory alignment requirements**. As a result, simply multiplying the number of bits in a **char (byte)** by the number of bytes in an arbitrary data type does not necessarily produce the number of bits used to represent that data type’s value. Instead, the actual number of “active” bits must be determined in some other way.

### Pointers
#### what is the output on each of the following?
```C
void process_var ( int x ) {
    x = 5 ;
}
void fun () {
    int x = 3 ;
    process_var (x) ;
    printf ( "%d\n" , x ) ;
    }
```

```C
/∗ Passing a pointer as an argument . ∗/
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

### Memory Addressing
Computers commonly address their memory in word-sized chunks. A **word** is a
computer’s natural unit for data. Its size is defined by the computers architecture.
Modern general purpose computers generally have a word-size of either 4 byte (32
bit) or 8 byte (64 bit). It should be noted, however, that modern
computers do in fact have multiple word-sizes and can address memory down to
individual bytes as well as up to at least their natural word size. To find out the natural word-size of a processor running a modern UNIX, one can
issue the following commands:
* getconf WORD_BIT
* getconf LONG_BIT

### Alignment
Computer memory alignment has always been a very important aspect of computing.
As we’ve already learned, old computers were unable to address improperly aligned
data and more recent computers will experience a severe slowdown doing so. Only
the most recent computers available can load misaligned data as well as aligned
data. The figures below should serve to be a good visualization of how alignment
works.

![single link list](images/allignment_1.PNG)


### Data Structure Alignment in struct

```C
 /*Listing 1: Example of a struct that needs padding*/
struct Foo {
  char x; // 1 byte
  short y // 2 bytes
  int z; // 4 bytes
};
```
This struct’s naïve would be 1 byte + 2 bytes + 4 bytes = `7 bytes`. The keen reader
will know, of course, that it’s actually going to be `8 bytes` due to padding.  
**A struct is always aligned to the largest type’s alignment requirements.** :boom: :heart:


```c
/* Listing 2: Example of an inefficient struct*/
struct Foo {
  char x; // 1 byte
  double y // 8 bytes
  char z; // 1 bytes
};

```
The struct’s naive size would be 1 byte + 8 bytes + 1 bytes = `10 bytes`. However,
its effective size is `24 byte!` :boom:  
The memory ineffiency can be minimized by reordering the members like so:
```C
/*Listing 3: Example of how reordering a struct can make it more memory efficient */
struct Foo {
  char x; // 1 byte
  char z; // 1 bytes
  double y // 8 bytes
};

```
Now it’s only 16 bytes which is the best we can do if we want to keep our memory
naturally aligned.  
###  How to Reduce Padding?
By now, it may be clear that padding is unavoidable. There is a way to minimize padding. **The programmer should declare the structure members in their increasing/decreasing order of size**.:revolving_hearts: :facepunch:

For more info, refer [here](https://wr.informatik.uni-hamburg.de/_media/teaching/wintersemester_2013_2014/epc-14-haase-svenhendrik-alignmentinc-paper.pdf)

### Dynamic allocation and deallocation

#### Allocation
`malloc `is a C standard library function that finds a chunk of free heap memory of the desired size and returns a pointer to it. Unlike stack, if you need to keep your data intact even after returning from function, you need to use heap memory. In case of stack, when the function exits all the automatic variables (local) will be removed.  When malloc is called, the heap manager allocates the required chunk of memroy in bytes and return a pointer to that chunk which is a void pointer. In order to use that space properly, the pointer needs to be typecasted to the proper type. The heap manager will allcoate some extra memory than the requested one where the extra one is used to keep the record of the memory thats allocated and used for the purpose of book-keeping and gives the pointer from that location only which matches the requested amount. Malloc will return NULL if it could not allcoate the requested amount of memory. So before using the space, its always good to check agaisnt NULL.
```C
int ∗ p = malloc ( sizeof ( int ) ) ;
```

#### Deallocation
`free` marks the memory associated with a specific address as no
longer in use. (It keeps track of how much memory was associated
with that address!).  
**Q. How does free() knows how much memory it needs to free since it only takes pointer to the space and not the size as argument?**
```C
free (p) ;
```

### Asking for memory: arrays
How can we ask memory for arrays?
* there are two ways-static and Dynamic

#### Statically allocated arrays
```C
int arr [ 5 ] ;
arr [ 1 ] = 6 ;
```
#### Dynamically allocated arrays

```C
int ∗ arr ;
arr = (int *) malloc (sizeof (int) ∗ 5) ;
arr [1] = 5 ;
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
p1 . first = 0 ; /∗ Note the ” . ” syntax . ∗/
```
#### Dynamically allocated structs
```C
struct pair ∗ pp = malloc ( sizeof ( struct pair ) ) ;
(∗ pp ) . first = 2 ;
pp−>second = 3 ; /∗ Note the −> syntactic sugar . ∗/
```
### typedef
Importance of typedef. We can make our code clean.
```C
typedef struct pair pairt ;
pairt p ;
```

```C
typedef struct pair {
  int first ;
  int second ;
} pairt ;
```

### enumeration constant
* Enumeration constant **is a list of constant integer values** as in
```C
enum boolean {NO, YES};
```
* The first name in an `enum` has value 0, the next 1 and so on, unless explicit values are specified. If not all values are specified, unspecified values continue the progression from the last specified value, as below.
```c
enum escapes { BELL = '\a', BACKSPACE = '\b', TAB = '\t',
NEWLINE = '\n', VTAB = '\v', RETURN = '\r' };
```
```C
enum months { JAN = 1, FEB, MAR, APR, MAY, JUN,
JUL, AUG, SEP, OCT, NOV, DEC };
/* FEB = 2, MAR = 3, etc. */
```
* Names in the different enumerations must be distinct. Values need not be distinct in the same enumeration.

* Enumerations provide a convenient way to associate constant values with names, an alternative to `#define` with the advantage that the values can be generated for you.
* Although variables of `enum` types may be declared, compilers need not check that what you store in such a variable is a valid value for the enumeration.
* Nevertheless, enumeration variables offer the chance of checking and so are often better than `#defines`
* `enum months `is a new data type. Variable of that type may be declared as needed.
```C
void DemonstrateEnumeration(void)
{
  enum JonesFamily            //defines data type enum JonesFamily
  {
    John, Marsha, Igor, Elmer //enumerator list
  };
  enum JonesFamily doDishes, dumpTrash; //variable declarations
  doDishes = John; //john's job is to dishes
  dumpTrash = Marsha; // Marsha's job is to dumpTrash
  if (dumpTrash == John)
    printf("John, dump that trash right now \n");
  doDishes = Elmer - Marsha;
}
```

```C
enum color {red, blue,green} favourite, acceptable, least_favorite;
```
is equivalent to
```C
enum color {red, blue,green};
enum color favourite, acceptable, least_favorite;
```
The enumeration tag `color`, allows an enumerated type to be referenced after its definition. Although  the alternative declaration
```C
enum {red, blue, green} favourite, acceptable, least_favorite;
```
declares the same variable and enumeration constant, the lack of a tag make it impossible to introduce more variables of the type in later declaration.
```C
int shepherd = 12;
{
  enum dog_breeds {shepherd, collie};
  /*hides outer declaration of the name "shepherd" */
  float collie;
  /*invalid redefiniton of he name "collie" */
}
```

```C
typedef enum BOOL { true = 0 , false = 1 } boolt ;
boolt b = true ;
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
* Memory leaks.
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


### Memory allignment of structure
1. **How your structure fits into memroy ?**

```C
#include <stdio.h>
typedef struct{
    short first;    //XX_,_(two byees of padding. padding is required here becoz we need to allign with int following it
    int second;     //XXXX
    short third;    //XX_,_(two bytes of padding) why do we need padding here?
                    //since in array of structure in order to allign it needs padding
  }Layout;
  int main(){
      printf("short %d \n",(int)sizeof(short));
      printf("int %d \n",(int)(sizeof(int)));
      printf("struct %d \n",(int)sizeof(Layout));

  }

//short 2 (in bytes)
//Int 4
//Layout 12--- why 12 ?? why not 2+2+4 = 8??
```

Now when the order is changed
```C
{
  typedef struct {
      short first; //XX   here these two allign with the last one. so total size here would be 8 bytes
      short third; //XX
      int second;  //XXXX
  }
}
```
* This is necessary to make sure that they are alligned in the memory space.
* **Note that in structure, the elements are layout in declaration order** :punch::punch:
* Struct size `!=` sum of member sizes
* All members must **“align”** with **largest** member size
* Each member has own alignment requirements
2. How your union fits into memory?
union is same as structure except that all of its members share the same base address

```C
typedef union{
    int Integer;    //therse two varibles share the same addr and the size of the union is as big
    float ReadNumber;  //as  its largest member.

}onethingoranother;
int main(){
    printf("int: %d \n", (int)sizeof(int)");
    printf("float: %d\n",(int)sizeof(float));
    printf("onethingoranother: %d \n",(int)(sizeof(onethingoranother)));
    // int: 4
    //float: 4
    //onethingoranother: 4
}
//Here the size of union is 4 byte long
```

You need to know what type the union is commonly holding. For this, we need **enumeration**.

```C
typedef enum{
    TheInteger; //these are simply integer values. If you don't assign here, compiler would put values from 0.(imp)
    TheFloat;
}whichThing;
int main(){
    onethingoranother var;
    var.Integer = 123;
}
whichThing type = TheInteger; //telling we are holding integer value
var.Float = 27.7;
type = TheFloat;
```

### Compile time information lost

```C
int numbers[] = {101,102,103};

int numbers[3] =  {101,102,103};

int numbers[3];  // note this array will not hold any meaningful values but garbage values

int numbers[3] = {101}; // remaining two values will be zeros
```


```C
#include <stdio.h>
int main()
{
    int numbers[3] = {101,102,103};
    int size = sizeof(numbers)/sizeof(numbers[0]);
    int *p = numbers;
    int *end = p + size; //now this will represent one beyond the array

    for (;p!=end;++P){
        print("%d \n",p);
    }
}
```

When it comes to the relationship between an array, pointers and functions, things get little much tricky.






```C
int main(){
  int numbers[3] = {101,102,103};
  int size = sizeof(numbers)/sizeof(numbers[0]);
  int *p = numbers;

  printf("sizeof(numbers) %d \n sizeof(p) %d \n", (int)sizeof(numbers),(int)sizeof(p));

}
//ans would be
// 12
// 4 (why not 12 in both???)
```
`4` byte here is not for the size of 1 four bype integer, but rather no. of bytes required for one address, one pointer to an integer. (**Remember** that  the pointer`p` is a variable whereas array name `numbers` is not. So that is the reason why `p` occupies `4` bytes while `numbers` occupies `12` bytes. Also, you can do the operations like `p++` etc on poiners while the operations like `numbers++` etc are illegal. :punch::boom:Refer to my note at [this.](https://github.com/krishnaramb/C/wiki/pointers-and-arrays#pointers-and-arrays)  

_Pls check if `double * fp;` also occupies 4 bytes??_

So, we have lost something in teh compile time. Although the pointer varaible can do anything that an array variable can do, it doesn't carry the same compile time information.

So, we could pass a pointer or an actual array  to a function, it makes no difference.

i.e. it does't have the size of the array information

if you write a function like this:

```C
void Print(int *numbers);

int main(){
    int numbers[3] = {101,102,103};
    int size  = sizeof(numbers)/sizeof(numbers[0]);
    int *p = numbers;
    Print(numbers);
    Print(p);
}
//What is the problem here??
```
Well, the Print function has no any idea to how many integers this pointer points to. So we need to pass the size of the array also.

```C
int *Print(int *begin, int *end) // half open range
{
    if (begin == end) return 0;
    int * largest = begin;

    for (;begin!=end;++begin){
      printf("%d \n,*begin");
      if (*largest < * begin){
        largest = begin;
      }
    }
    return largest;
}

int main(){
  int numbers[] = {1,4,5,6,3};
  int size = sizeof(numbers)/sizeof(numbers[0]);
  int *largest = Print(numbers,numbers+size);
  if (largest){
    printf("largest %d \n",*largest);
  }
}
```

### function prototyping
* If arguments are declared by a function prototype, as the normally should be, the declaration causes automatic coercion of any arguments when the function is called.
* Thus, given a function prototype for `sqrt:`  
`double sqrt(double)` the call  
`root2 = sqrt(2)`  
coerces the integer `2` into the double value` 2.0 `without any need for a cast.

### functions and program structures
* when arguments are properly declared, appropriate type coercions are performed automatically

### External variable
* A C program consists of a set of external objects, which are either variables or functions.
* The adjective `external` is used in contrast to `internal`, which describes the arguments and variables defined inside functions.
* **External variables are defined outside of any function, and are thus potentionally available to many functions**
* Functions themselves are always external, because C does not allow functions to be defined inside other functions.
* By default, external variables and functions have the property that all references to them by the same name, **even from functions compiled separately**, are references to the same thing. (The standard calls this property **external linkage**.):sparkling_heart::sunny::heavy_check_mark:
* Because external variables are globally accessible, they provide an alternative to function arguments and return values for communicating data between functions
* Any function may access an external variable by referring to it by name, if the name has been declared somehow.
* External variables are also useful because of their greater scope and lifetime.
* Automatic variables are internal to a function; they come into existence when the function is entered, and disappear when it is left.
* External variables, on the other hand, are permanent, so they can retain values from one function invocation to the next.
* Thus if two functions must share some data, yet neither calls the other, it is often most convenient if the shared data is kept in external variables rather than being passed in and out via arguments.
* **A variable** is **external** if it is defined outside of any function.

### Scope Rules
* The functions and external variables that make up a C program need not all be compiled at the same time; the source text of the program may be kept in several files, and previously compiled routines may be loaded from libraries.
* Among the questions of interest are
  * How are declarations written so that variables are properly declared during compilation?
  * How are declarations arranged so that all the pieces will be properly connected when the program is loaded?
  * How are declarations organized so there is only one copy?
  * How are external variables initialized?
* The `scope` of a name is the part of the program within which the name can be used
* For an automatic variable declared at the beginning of a function, the scope is the function in which the name is declared.
* Local variables of the same name in different functions are unrelated. The same is true of the parameters of the function, which are in effect local variables.
* The scope of an external variable or a function lasts from the point at which it is declared to the end of the file being compiled.For example, if main, sp, val, push, and pop are defined in one file, in the order shown above, that is,
  ```c
  main() { ... }
  int sp = 0;
  double val[MAXVAL];
  void push(double f) { ... }
  double pop(void) { ... }
  ```
  then the variables `sp` and `val` may be used in push and pop simply by naming them; no further declarations are needed. But these names are not visible in main, nor are push and pop themselves.
* On the other hand, if an external variable is to be referred to before it is defined, or if it is defined in a different source file from the one where it is being used, then an **`extern` declaration is mandatory**.
* It is important to distinguish between the **declaration** of an _external variable_ and its **definition**. A declaration announces the properties of a variable **(primarily its type)**; **a definition** also causes storage to be set aside. :boom: :punch: If the lines
  ```c
  int sp;
  double val[MAXVAL];
  ```
  appear outside of any function, they **define** the external variables `sp` and `val`, cause storage to be set aside, and also serve as the **declarations** for the rest of that source file
* On the other hand, the lines
  ```c
  extern int sp;
  extern double val[];
  ```
  _declare_ for the rest of the source file that `sp` is an `int` and that `val` is a `double array` (whose **size** is **determined elsewhere**), but **they do not create the variables or reserve storage for them**.
* There must be only one `definition` of an external variable among all the files that make up the source program; other files may contain `extern` declarations to access it. (There may also be `extern` declarations in the file containing the definition.) Array sizes must be specified with the definition, but are optional with an `extern` declaration.
* **Initialization of an external variable goes only with the definition.**
* For example, the functions `push` and `pop` could be defined in one file, and the variables `val` and `sp` defined and initialized in another. Then these definitions and declarations would be necessary to tie them together

    _in file1:_
    ```c
    extern int sp;
    extern double val[];
    void push(double f) { ... }
    double pop(void) { ... }
    ```
      _in file2:_
    ```c
      int sp = 0;
      double val[MAXVAL];
    ```
  Because the `extern` declarations in _file1_ lie ahead of and outside the function definitions, they apply to all functions; one set of declarations suffices for all of _file1_. This same organization would also bee needed if the definition of `sp` and `val` followed their use in one file.

### Static Variables
* The `static` declaration, applied to an external variable or function, limits the scope of that object to the rest of the source file being compiled.
* Static storage is specified by prefixing the normal declaration with the word `static`. If the two routines and the two variables are compiled in one file, as in
  ```c
  static char buf[BUFSIZE]; /* buffer for ungetch */
  static int bufp = 0; /* next free position in buf */
  int getch(void) { ... }
  void ungetch(int c) { ... }
  ```
  then no other routine will be able to access `buf` and `bufp`, and those names will not conflict with the same names in other files of the same program.
* In the same way, the variables that `push` and `pop` use for stack manipulation can be hidden, by declaring `sp` and `val` to be static.
* The external `static` declaration is most often used for variables, but it can be applied to functions as well. Normally, function names are global, visible to any part of the entire program. If a function is declared `static`, however, its name is invisible outside of the file in which it is declared.
* The `static` declaration can also be applied to internal variables. Internal `static` variables are local to a particular function just as automatic variables are, but unlike automatics, they remain in existence rather than coming and going each time the function is activated. This means that internal `static` variables provide private, permanent storage within a single function.

### Register Variables
* A `register` declaration advises the compiler that the variable in question will be heavily used. The idea is that `register` variables are to be placed in machine registers, which may result in smaller and faster programs. But compilers are free to ignore the advice.

* The register declaration looks like
  ```c
  register int x;
  register char c;
  ```

* The `register` declaration can only be applied to automatic variables and to the formal parameters of a function. In this later case, it looks like
  ```c
  f(register unsigned m, register long n)
  {
  register int i;
  ...
  }
  ```
* In practice, there are restrictions on register variables, reflecting the realities of underlying hardware.
* Only a few variables in each function may be kept in registers, and only certain types are allowed. Excess register declarations are harmless, however, since the word `register` is ignored for excess or disallowed declarations.
* And it is not possible to take the address of a register variable, regardless of whether the variable is actually placed in a register
* The specific restrictions on number and types of register variables vary from machine to machine.

### Block Structure
* In C,functions may not be defined within other functions.
* On the other hand, variables can be defined in a block-structured fashion within a function.
* Automatic variables, including formal parameters, hide external variables and functions of the same name. Given the declarations
  ```c
  int x;
  int y;
  f(double x)
  {
  double y;
  }
  ```
  then within the function `f`, occurrences of `x` refer to the parameter, which is a `double`; outside f, they refer to the external `int`. The same is true of the variable `y`.
### Initialization
* In the absence of explicit initialization, external and static variables are guaranteed to be initialized to zero; automatic and register variables have undefined (i.e., garbage) initial values.
* Scalar variables may be initialized when they are defined, by following the name with an equals sign and an expression:
  ```c
  int x = 1;
  char squota = '\'';
  long day = 1000L * 60L * 60L * 24L; /* milliseconds/day */
  ```
* For external and static variables, the initializer must be a constant expression; the initialization is done once, conceptionally before the program begins execution.
* For automatic and register variables, the initializer is not restricted to being a constant: it may be any expression involving previously defined values, even function calls.
* An array may be initialized by following its declaration with a list of initializers enclosed in braces and separated by commas. For example, to initialize an array days with the number of days in each month:
  ```c
  int days[] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 }
  ```
  When the size of the array is omitted, the compiler will compute the length by counting the initializers, of which there are 12 in this case.
* If there are fewer initializers for an array than the specified size, the others will be zero for external, static and automatic variables.
* Character arrays are a special case of initialization; a string may be used instead of the braces and commas notation:
  ```c
  char pattern = "ould";
  ```
  is a shorthand for the longer but equivalent
  ```c
  char pattern[] = { 'o', 'u', 'l', 'd', '\0' };
  ```
  In this case, the array size is five (four characters plus the terminating '\0').



### million dollar question
**Can you declare a character pointer (but not initialize it) and pass as a reference to  other function so that other function can work on the addr ref and return values??** <br>
same as [https://github.com/krishnaramb/C/blob/master/variable_passing.c](https://github.com/krishnaramb/C/blob/master/variable_passing.c)

### Initialization of Pointer Arrays
* Consider the problem of writing a function `month_name(n)`, which returns a pointer to a character string containing the name of the `n-th` month.
* This is an ideal application for an **internal static array**. `month_name` contains a private array of character strings, and returns a pointer to the proper one when called
  ```c
  /* month_name: return name of n-th month */
  char *month_name(int n)
  {
    static char *name[] = {
    "Illegal month",
    "January", "February", "March",
    "April", "May", "June",
    "July", "August", "September",
    "October", "November", "December"
    };
    return (n < 1 || n > 12) ? name[0] : name[n];
  }
  ```
* The initializer is a list of character strings; each is assigned to the corresponding position in the array
* The characters of the `i-th` string are placed somewhere, and a pointer to them is stored in `name[i]`.
* Since the size of the array name is not specified, the compiler counts the initializers and fills in the correct number.

### Static Arrays in C
* A static array has the following characteristics:
  - It has a **local scope**. Thus, it can be used only within the block in which it is defined.
  - It is **initialized only once**, the first time the control passes through its declaration.
  - If a static array is **not explicitly initialized**, its elements are initialized with the default value which is **zero** for arithmetic types (`int`, `float`, `char`) and `NULL` for pointers.
  - A static array has **a lifetime till the end of program execution**. Thus, a static array defined within a function is not destroyed when control leaves that function and the value of this array is available the next time the function is called
* if we have not used static array above, the variable `name` gets initialized each time the function is called and the function would be quite inefficient.
* Using static array can increase the execution of the program
* static is the storage class whereas const is a qualifier which is like a flag which tells the compiler that the value is readonly. If you want your static array values not be changed, you can do it as static const.

### nested structure and union [REF2](https://stackoverflow.com/questions/252552/why-do-we-need-c-unions)
*  There is another use for union. Unions can be used, not for one interpretation of two different piece of data, but to get two different interpretation of the same data. For Example
```c
union bits32_tag{
  int whole;                          //one 32-bit value
  struct {char c0, c1, c2, c3;}byte;  //four 8-bit bytes
}value;
```
* This union allows the programmer to extract the full 32-bit value or the individual byte fields `value.byte.c0` and so on.

```c
union
{
  int i;
  float f;
} u;

// Convert floating-point bits to integer:
u.f = 3.14159f;
printf("As integer: %08x\n", u.i);
```

* Unions are also sometimes used to implement pseudo-polymorphism in C, by giving a structure some tag indicating what type of object it contains, and then unioning the possible types together:
```c
enum Type { INTS, FLOATS, DOUBLE };
struct S
{
  Type s_type;
  union
  {
    int s_ints[2];
    float s_floats[2];
    double s_double;
  };
};

void do_something(struct S *s)
{
  switch(s->s_type)
  {
    case INTS:  // do something with s->s_ints
      break;

    case FLOATS:  // do something with s->s_floats
      break;

    case DOUBLE:  // do something with s->s_double
      break;
  }
}
```
* This allows the size of `struct S` to be only `12` bytes, instead of `28`.
* Unions are particularly useful in Embedded programming or in situations where direct access to the hardware/memory is needed. Here is a trivial example
```c
typedef union
{
    struct {
        unsigned char byte1;
        unsigned char byte2;
        unsigned char byte3;
        unsigned char byte4;
    } bytes;
    unsigned int dword;
} HW_Register;
HW_Register reg;
```
* Then you can access the `reg` as follows. Endianness (byte order) and processor architecture are of course important.
```c
reg.dword = 0x12345678;
reg.bytes.byte3 = 4;
```
* Another useful feature is the bit modifier:
```c
typedef union
{
    struct {
        unsigned char b1:1;
        unsigned char b2:1;
        unsigned char b3:1;
        unsigned char b4:1;
        unsigned char reserved:4;
    } bits;
    unsigned char byte;
} HW_RegisterB;
HW_RegisterB reg;
```

* With this code you can access directly a single bit in the register/memory address:
```c
x = reg.bits.b2;
```





[REF1](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-088-introduction-to-c-memory-management-and-c-object-oriented-programming-january-iap-2010/lecture-notes/MIT6_088IAP10_lec02.pdf)<br>
[https://www3.ntu.edu.sg/home/ehchua/programming/cpp/cp4_PointerReference.html](https://www3.ntu.edu.sg/home/ehchua/programming/cpp/cp4_PointerReference.html)
