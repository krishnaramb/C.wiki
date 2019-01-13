###  Incomplete (Forward) Declarations  

* An incomplete declaration is the keyword `class` or `struct` followed by the name of a class or structure type.
* It tells the compiler that the named `class` or `struct` type exists, but doesn't say anything at all about the member functions or variables of the `class` or `struct`; this omission means that it is a (seriously) incomplete declaration of the type
* Usually the **compiler will be supplied with the complete declaration later in the compilation** :heart:, which is why an incomplete declaration is often called a **forward declaration** :fire::punch: - it is an advance forward announcement of the existence of the type.
* Since an incomplete declaration doesn't tell the compiler what is in the
`class` or `struct`, _until the compiler gets the complete declaration, it won't be able to compile code that refers to the members of the class
or `struct`, or requires knowing the size of a `class` or `struct` object_ (_**to know the size requires knowing the types of the member variables**_)
* **Use an incomplete declaration in a header file whenever possible.** :
* By using an incomplete declaration in a header file, we can
eliminate the need to `#include` the header file for the `class` or `struct`, which reduces the coupling, or dependencies, between modules, resulting in faster compilations and easier development.
* If the `.cpp` file needs to access the members of the `class` or `struct`, it will then
`#include` the header containing the complete declaration.

###  When will an incomplete declaration work in a header file?
* `X` will be the `class` or `struct` type that is being incompletely declared, and `A.h` will be the header file
that contains the incomplete declaration of `X`. `A.cpp` will be the implementation file which will typically `#include` the complete declaration in `X.h` so that it can make full use of `X`. Instead of `"class or struct"`, we'll just say "`class`" in what follows

* **If the class type `X` appears only as the type of a parameter or a return type in a function prototype.**
  - When it comes time for the compiler to actually compile a call to the function in `A.cpp`, it will have the complete declaration X so that it knows how to generate the code for the call - for example, it will need to know how big an object to push on to the function call stack
  - But the header file needs only the incomplete declaration to successfully declare a function that takes an X parameter or returns an `X` value
  - For example, we could declare a function prototype in `A.h` like this:

    ```c++
    class X;
    X foo(X x);
    ```
* If the class type `X` is referred to only by pointer (`X*)` or reference (`X&`), even as a member variable of a class declared in `A.h`.
  - The compiler does not have to know how big an object is, nor what its contents are, to understand a pointer (or reference) to that type of object (references are usually implemented in terms of pointers).
  - **This is because an address is an address, regardless of what kind
of thing is at that address, and addresses are always the same size regardless of what they point to**
  - The compiler can enforce type-safety of pointers perfectly well without having to know anything more than the type name about the pointed-to objects.
  - So `A.h` could contain something like the following:

```c++
class X;
   class A {
    /* other members */
     private:
       X* x_ptr;
       X& x_ref;
   };
  ```
  - Of course, any code that actually dereferences the pointer, or uses member variables or functions of X, or requires knowing how big X is, will require the complete declaration; thus the `A.cpp` file will typically `#include "X.h"`.

* If you are using an opaque type `X` as a member variable of a class declared in `A.h`
  - This is a type referred to only through a pointer, and whose complete declaration is not supposed to be available, and is not in any header file. Thus an incomplete declaration of the type is the only declaration your code will ever make or need either in `A.h` or `A.cpp`.

### When will an incomplete declaration not work in a header file?

* If your `A.h` header file declares a `class A` in which the incompletely declared type X appears as the type of a member variable.
  - The class type A itself cannot be completely declared unless the compiler at least knows how big an object of that type is, which requires that all of  the member variable types be completed declared.
  - The following will produce a compile error:
  ```c++
  class X;
    class A {
    private:
      X x_member; // error - can't declare a member variable of incomplete type!
   };
  ```

* If your `A.h` header file declares a class A in which the incompletely declared type X is a base class (A inherits from X).
  - The class type A itself cannot be completely declared unless the compiler at least knows how big an object of that type is, which requires that it know the types of all of the  member variables in the base class; the complete declaration is necessary for this.
  - So the following also fails to compile:

  ```c++
  class X;
  class A : public X { // error - base class is incomplete type}
  ```

### Declaring classes (or structs) that refer to each other

* Forward declarations are essential for the following problem: Suppose we have two classes whose member functions make use of either parameters or member functions of the other class.
* Here is a simple, but nasty example - only a couple of member functions are
shown, but having additional member variables and functions does not change the problem.

```c++
class A {
public:
  void foo(B b)!! // Ex. 1: a parameter of the other class type
    {
      b.zap();!// Ex. 2: call a member function of the other class
    }
  void goo()
    {/* whatever */}
};
class B {
public:
  void zot(A a)!! // Ex. 3: a parameter of the other class type
    {
      a.goo();!// Ex. 4: call a member function of the other class
    }
  void zap()
    { /* whatever */ }
};
```
* The compiler will balk when it tries to compile this bit of code. The problem is that when it compiles the declaration of class A, it won't be able to understand the line labeled Ex. 1 - it hasn't seen a declaration of B yet.
* Obviously it would have a problem with Ex. 2, because it doesn't know about function zap either.
* But if the compiler could somehow understand the class A declaration, it would
then have no problem with class B, because it would already know about class A when it sees Ex. 3 and Ex. 4.
* However, since the compiler can't compile the class A declaration, it will not be able to compile the class B declaration either.
* **Sometimes you can fix this declaration-ordering problem by simply putting the declarations in reverse order, so that the compiler has already seen everything it needs to know when it sees each declaration**
* But in this diabolical example, reversing the declarations
won't work because class B uses things in class A - we would just get the same compiler error messages on the other class
* What we need is some way of telling the compiler just enough about class B to allow it to compile the class A declaration, and put off requiring any more information about B until it has processed the complete B declaration.

### Incomplete declarations to the rescue! Oops, not yet
* Adding a forward declaration of B to the above example would look like this:
```c++
class B;// forward incomplete declaration - class B will be fully declared later
class A {
public:
  void foo(B b) // Ex. 1: a parameter of the other class type
  {
    b.zap();   // Ex. 2: call a member function of the other class
  }
  /* rest omitted to save space */
};
class B {
  public:
  /* rest omitted to save space */
};
```
* This helps, but there is still a problem. When the compiler sees line Ex. 1, it is happy with the class name B because it has been told that B is the name of a class.
* But Ex. 2 is still a problem because the compiler hasn't seen the whole class declaration of B, and so
doesn't know how to generate machine code for a call to the function named zap
* **This is a fatal compile error. So just providing the
name of to-be-declared class in a forward declaration is not enough in this case**.

### A bit of re-arranging does the trick!
* Here's how we solve this problem. We take the function definitions out of the first class declarations, so that the compiler will see all of the second class before it has to compile the code for the first class functions. Here is how the example would look:
```c++
class B;!// forward incomplete declaration - class B will be fully declared later
class A {
public:
  void foo(B b); // Ex. 1:
  /* rest omitted to save space */
};
class B {
public:
/* rest omitted to save space */
};
// the function definition later or in a separate .cpp file
void A::foo(B b)! // Ex. 1B: define A's foo function after the B declaration! !
{
 b.zap();!! // Ex. 2: call a member function of the other class
}
```
* **This example now compiles successfully;** here is the story: When the compiler sees line Ex. 1, which is now just a function prototype, it knows that `B` is the name of a `class` (from the _forward declaration_), and since we have only a function prototype here, we are no longer trying to call the still-unknown `zap` member function in `B`.
* The compiler simply records the `foo` prototype and
continues. The compiler can then handle the `class B` declaration with no problem because it got all it needed from the `class A` declaration. Notice the scope operator `::` that tells the compiler that this foo is the one prototyped in the class A declaration.

* The compiler can handle the previously problematic Line Ex. 2 because it is now knows about B's zap member function.

###  Typedef and tag
* C has three ways of defining new types. struct, union and enum
* typedef defines aliases, not types :sparkling_heart:
* All three of these type-defining keywords share some syntax. In particular, structures, unions, and enumerations use tags.
* **These tags live in the ‘tag’ name space**;:maple_leaf::sparkling_heart: **all three keywords share a single tag
name space, so if you have a `struct blat`, you cannot also have a `union blat`, nor an `enum blat`** :punch::punch:
* While the tags are optional, there is rarely a good reason to omit them, and I prefer to think of the tag as the ‘true
name’ of the type.
* In essence, `struct blat { int x; };` really means ‘define a new type named blat’
(with one integer as its sole member).
* We can refer back to these types by repeating the type-name at any point.
* A future `struct blat this_blat;` defines a variable using the type we just defined.
* **Importantly, we can also refer forward to types we have not yet defined.**
* This allows self-referential and mutually-referential types, including simple data
structures like linked lists.
* Type names (as declared or defined by the `struct` keyword and a tag) spring into being as soon as they are
mentioned.
* This is often convenient, but carries a price: **misspelled type names are not caught, as they simply
create a new type.**
* A C compiler is usually not able to distinguish between the case in which the programmer
wanted to create a new type, and the one in which the programmer simply misspelled the type name. For this reason, some C programmers prefer to use `typedef` aliases.
* Consider the following code fragment:
```c
struct temperature;
void apply_heat(struct temperature *);
void remove_heat(struct tempure *);
```

* The ‘vacuous’ declaration of `struct temperature` serves to declare that the type exists, without actually
defining it. **This creates an incomplete type.** :punch:
* We then declare two functions taking **pointers** to this incomplete
type (this is OK as we can always use a pointer to an incomplete type, whether or not we will eventually
complete it in this translation unit).
* Unfortunately, we dropped quite a few keystrokes from one of the function
declarations: `remove_heat()` actually takes a `struct tempure *`. **Since type names spring up as soon
as they are mentioned, this is not actually an error** :punch::sparkling_heart:
* Better compilers will often produce a warning here, because the type we created here was declared in an inner
scope.
* Specifically, anything inside the parentheses of a function prototype has ‘_prototype scope_’. An incomplete type can only be completed in the same scope in which it was created, and can only be referred-to (as with pointers) in that scope
or any more-deeply-nested scope. Since the prototype scope ends immediately, we can never refer to that
particular type again, and there is no way to pass a valid argument to the `remove_heat()` function. Thus,
we are probably well-served by a compiler that complains that this type's scope is so limited as to be useless.
* those who use `typedefs` almost invariably invent a typographic convention (or several
conventions) to make them stand out. If we can tell at a glance that some identifier is a typedef-alias, the
syntactic problem vanishes. In my experience, the three most common conventions are:

- [ ] Appending `_t` to the name, producing identifiers like `uid_t`, `pthread_t`, and so on. (The T here
stands for ‘type’. Note that POSIX reserves all such identifiers.)
- [ ] Using an initial capital letter for the identifier (provided, of course, that initial capitals are never used for
other purposes).
- [ ] Spelling the name in all-capitals, like Standard C's `FILE` type. :sparkling_heart::maple_leaf::fire:

* Suppose we rewrite the earlier code fragment to use a typedef-name to alias the incomplete structure type, and then use the alias in the function prototypes:

```c++
typedef struct temperature TEMPERATURE;
void apply_heat(TEMPERATURE *);
void remove_heat(TEMPURE *);
```
* While the actual type-declaration still happens because of the `struct` keyword, we now get a compiler
diagnostic for the third line, because the misspelled identifier is not a typedef-name.
* Moreover, we get a diagnostic from any such misspelling, not just those in prototype scopes seen by good compilers (although in my experience, prototype scopes are where the vast majority of such misspellings occur anyway, and compilers have gotten much better in the last few decades)


### Creating self- and mutually-referential types
* It is always safe to write a ‘vacuous’ declaration (one without the braces and contents) for any structure type, but it is often not required.
* A type-name springs into being (at the current scope) the first time it is mentioned,
unless, of course, it already exists at this or some outer scope.
* Thus, a vacuous declaration is required only if:
  - the first mention of the type will be at an inner scope, such as a prototype declaration, or
  - we are in some inner scope (such as a function or a block within a function), and we want to define a new
type that has the same name as an existing type at some outer scope, for use in mutually-referential

* The second situation above hardly ever occurs, and is generally a bad idea, for much the same reason as it is a bad idea to have a file-scope (‘global’) variable with the same name as a block-scope (local) variable: it becomes too confusing to talk or reason about code with radically different entities which all have the same name.

* **The classic self-referential structure is a linked list**. Let us consider a somewhat more complicated data structure, in which we have a list of items that themselves have sub-lists, and the sub-lists can refer back to the top level lists.

* For instance, in an operating system kernel, we might have a list of files, in which each file
contains of a list of cached file-blocks. At the same time, each cached file-block needs to point back to its
containing file.
```c
struct fileinfo;
struct cached_block;
struct fileinfo {
  struct fileinfo *fi_next; /* list of all files */
  struct cached_block *fi_blks; /* cached blocks for this file */
    /* ... */
};
struct cached_block {
  int cb_lbn; /* logical block number */
  struct cached_block *cb_next; /* next cached block for this file */
  struct fileinfo *cb_file; /* file containing this block */
  /* ... */
};
```
* Here, each data structure needs a pointer to the other data structure. There is no way we can completely define both types without mentioning the other type.
* Fortunately, C's type-names simply spring into being as needed, so this works whether or not we pre-declare the types.


* **If we wish to use typedefs, however, we have a problem**. At least one of typedef must occur first, but because typedef-names do not simply ‘_spring into being_’ we cannot use both typedef names until we have defined both.
* But this is not really a serious problem after all: **all we have to do is define the type-names and create the aliases, then complete the two types** :sparkling_heart: :revolving_hearts:
```c
struct fileinfo;
struct cached_block;
typedef struct fileinfo FILEINFO;
typedef struct cached_block CACHED_BLOCK

struct fileinfo {
  FILEINFO *fi_next; /* list of all files */
  CACHED_BLOCK *fi_blks; /* cached blocks for this file */
  /* ... */
};
struct cached_block {
  int cb_lbn; /* logical block number */
  CACHED_BLOCK *cb_next; /* next cached block for this file */
  FILEINFO *cb_file; /* file containing this block */
  /* ... */
};
```
* **The two keys here are to remember that it is the `struct` keyword that defines the type, and that we can use incomplete type names whenever we like, provided we stick with pointers to those incomplete types**.

* C programmers get into trouble when they think -- logically enough, but incorrectly -- that it is the `typedef` keyword that defines the types, and attempt to omit the structure tags, giving something like:
```c
typedef struct {
  FILEINFO *fi_next; /* list of all files */
  CACHED_BLOCK *fi_blks; /* cached blocks for this file */
} FILEINFO;
typedef struct {
  int cb_lbn; /* logical block number */
  CACHED_BLOCK *cb_next; /* next cached block for this file */
  FILEINFO *cb_file; /* file containing this block */
} CACHED_BLOCK;
```
* which of course does not work at all. A simple set of rules to remember, that always work, are:
  - **Always use structure tags**.
  - Write vacuous declarations up front.
  - If you are going to use `typedef`s at all, write all of them up front too, after the vacuous declarations.
* Note that if you do use typedefs, and you avoid the situation I describe as a ‘bad idea’ -- that is, you always avoid defining an inner-scope type with the same name as some outer-scope type -- you can always omit the initial vacuous structure declarations.((Exercise: why?))

### Handles and opaque structures
* Designing all functions that work with `structs` to use pointers to the `structs` also has the added bonus of allowing us to be agnostic about how best to create the `struct` in the first place.
* Both of the following alternatives are legitimate:
```c
int main() {
  struct big_struct B;
  init_big_struct(&B);
  return 0;
}
```

```c
int main() {
  struct big_struct *B = malloc(sizeof(big_struct));
  init_big_struct(B);
  free(B);
  return 0;
}
```
* The second alternative is even preferable in cases where the creation and destruction of the struct are far
separated in time and space.

### Handles
* A variant on the strategy that uses `malloc` to allocate a `struct` is a strategy that relies on a utility function to do the memory allocation for you as part of the initialization process. Here is a variant on the last example that uses this approach:

```c
struct big_struct {
  int a;
  double b;
  char c[64];
};
void init_big_struct(struct big_struct **A) {
  *A = malloc(sizeof(big_struct));
  (*A)->a = 0;
  (*A)->b = 0.0;
  (*A)->c[0] = '\0';
}
void free_big_struct(struct big_struct *A) {
  free(A);
}
int main() {
  struct big_struct *B;
  init_big_struct(&B);
  free_big_struct(B);
  return 0;
}
```
* In this example `init_big_struct` works with a pointer to a pointer variable. Since we have a pointer to the pointer variable, we can modify the pointer variable by assigning to a dereference.
* init_big_struct makes use of this capability to allocate the structure with `malloc` and assign the address that `malloc` returns to the original pointer variable.
* **This technique of passing a pointer to a pointer is widely used. A pointer to a pointer variable is commonly known as a handle**.:sparkling_heart: :maple_leaf:

### Opaque structs
* The handle technique makes possible another common programming trick, the opaque structure. In this
technique a set of functions in a package all work with a common structure. An added twist is that the exact
nature of the structure is hidden from the outside world.

* Here is some code to show how this works. Suppose we want to make a package that sets up a particular
structure and then offers a set of functions designed to work with this structure. To do this we would first set up a header file, `my_struct.h`:
```c
struct my_struct {
  int n;
  char mystery[16];
};
void init_my_struct(struct my_struct **A);
void do_something(struct my_struct *A,int x);
void free_my_struct(struct my_struct *A);
```

* A client program would then look something like this:

```c
#include "my_struct.h"
int main() {
  struct my_struct *B;
  init_my_struct(&B);
  do_something(B);
  free_my_struct(B);
  return 0;
}
```

* Here now is the implementation file for this package, `my_struct.c`

```c
#include "my_struct.h"
struct real_struct {
  int n;
  double y;
  int m;
  char padding[4];
};
void init_my_struct(struct my_struct **A) {
  *A = malloc(sizeof(my_struct));
  struct real_struct *B = (struct real_struct*) *A;
  B->y = 0.0;
  B->m = 42;
}
void do_something(struct my_struct *A,int x) {
  struct real_struct *B = (struct real_struct*) A;
  B->m = x;
}
void free_my_struct(struct my_struct *A) {
  free(A);
}
```
* What is going on here is that the `my_struct` package advertises a structure definition to the world and then claims to be able to do things with that structure.
* Behind the scenes, though, the package is really working with a `real_struct` structure and not a `my_struct`.
* **It can carry off this bit of trickery because `real_structs` are cleverly
designed to have exactly the same size as a `my_struct`** :sparkling_heart: :revolving_hearts:
*  The package takes any pointer to a `my_struct` that it
receives and immediately **type casts the pointer to the actual structure type** the package uses.
* **This is essential, because the package is going to make use of some fields in the structure that do not appear in the version presented to the outside world**

* In any case where the structure definition that a package presents to the outside world does not present complete information about what is really going on behind the scenes, we say that the public structure, `my_struct`, is an example of an **opaque structure** :sparkling_heart:.

* Behind the scences, all pointers to `my_structs` are really pointers to `real_structs`, and we say that the `real_struct` is the implementation type.

* **Why carry out this trickery?**
* The main motivation is change management. Suppose the designers of the package in question suspected that their package may have to evolve over time and may eventually need to add new capabilities.
* As those new capabilities came on line, they may cause the package designers to change the
`real_struct` data type.
* If the package designers had put the actual structure of the `real_struct` in the header file they would have opened themselves up to a problem.
* Once clients could see the actual structure of a `real_struct` they could write code that relies on that information.
* If the structure of the `real_struct` changed in a later version of the package, that client code would suddenly break.
* By hiding the actual structure in the package and only advertising an **opaque version** of the `struct` to the outside world, the package designers make it
easier to change the `real_struct` definition in a later version without breaking client code.


### Typedef to a function pointers
###  How can we use union inside struct or struct inside union and why?
