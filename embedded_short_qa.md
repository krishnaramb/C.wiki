### Contents
[What is Little/Big Endian](#what-is-littlebig-endian)  
[Multiple choice Questions](#multiple-choice-questionssource)  
[Introduction to the volatile keyword](#introduction-to-the-volatile-keyword)  




### What is Little/Big Endian?
* Endianness refers to which bytes are most significant in a **multi-byte data type** :punch:
*  In a big endian machine, the leftmost byte (the one with the lower address) is the most significant (**big-end first**) :punch: :fire: :sparkling_heart:
*  In a little­ endian machine, the rightmost byte is the most significant (**little-end first**):heartpulse:
* For example the 32 bit hexadecimal number `16#ABCDEF42#` will on a big-endian machine be stored in 4 consecutive bytes in the following order: `AB CD EF 42`.
* The same 32 bit number would on a little-endian machine be saved in the following byte order: `42 EF CD AB`
* Examples of little-endian machines are the Intel x86. Examples of big-endian machines are: Motorola 68k and the PowerPC
* More insight on this can be found [here](https://betterexplained.com/articles/understanding-big-and-little-endian-byte-order/)
* Pointers are a key part of programming, especially the C programming language. A pointer is a number that references a memory location. It is up to us (the programmer) to interpret the data at that location
* **In C, when you cast a pointer to certain type (such as a `char *` or `int *`), it tells the computer how to interpret the data at that location.**:revolving_hearts:

```c
void *p = 0; // p is a pointer to an unknown data type
             // p is a NULL pointer -- do not dereference
char *c;     // c is a pointer to a char, usually a single byte
```
* **Note that we can't get the data from `p` because we don't know its type.** `p` could be pointing at a single number, a letter, the start of a string, your horoscope, an image -- **we just don't know how many bytes to read, or how to interpret what's there.** :fire::punch:

* Now, suppose we write `c = (char *)p;`
* Ah -- now this statement tells the computer to point to the same place as `p`, and interpret the data as a single character (`char` is typically a single byte, use `uint8_t` if not true on your machine). In this case, `c` would point to memory location 0, or byte W.
* **if we have a pointer to a single byte (`char *`, a single byte), we can walk through memory, reading off a byte at a time.** ::kiss::hibiscus::four_leaf_clover: We can examine any memory location and the endian-ness of a computer won't matter -- every computer will give back the same information.
* Problems happen when computers try to read multiple bytes. Some data types contain multiple bytes, like long integers or floating-point numbers. A single byte has only 256 values, so can store 0 - 255.
* **Now problems start - when you read multi-byte data, where does the biggest byte appear?**
* Big endian machine: Stores **data big-end first**. When looking at multiple bytes, the first byte (lowest address) is the biggest.
* Little endian machine: Stores data **little-end first**. When looking at multiple bytes, the first byte is smallest.
* Again, endian-ness does not matter if you have a single byte. If you have one byte, it's the only data you read so there's only one way to interpret it (again, because computers agree on what a byte is).


```c
// finding whether a processor is big-endian or little endian
#include <stdio.h>
int main()
{
   unsigned int i = 1;
   char *c = (char*)&i;
   if (*c)    
       printf("Little endian");
   else
       printf("Big endian");
   getchar();
   return 0;
}
```
### Multiple choice Questions:[source](https://barrgroup.com)
* **Which of the following is the most portable way to declare a C preprocessor constant for the number of seconds in a (non-leap) calendar year?**
  - `#define SECONDS_PER_YEAR 60 * 60 * 24 * 365`
  - `#define SECONDS_PER_YEAR 60 * 60 * 24 * 365;`
  - `#define SECONDS_PER_YEAR (60 * 60 * 24 * 365UL)`
  - `#define SECONDS_PER_YEAR (60 * 60 * 24 * 365)`
  - ANS(C)
* **Which of the following is the most flexible way to declare a C preprocessor macro that takes two arguments and returns the smaller of their two values?**
  - `#define MIN(A, B) ((A) < (B) ? (A) : (B))`
  - `#define MIN(A, B) { if (A < B) A; else B; }`
  - `#define MIN(A, B) ((A < B) ? A : B)`
  - `#define MIN(A, B) A < B ? A : B;`
  - ANS(A)
* **Which of the following constructs can be used to create a portable infinite loop in C?**
  - `while (1) { ... }`
  - `for (;;) { ... }`
  - `loop: ... goto loop;`
  - `All of the above`
  - ANS(D)
* **Which of the following statements accurately describes a use of C's static keyword?** :revolving_hearts:
  - A variable declared static within the body of a function maintains its value between function invocations
  - A variable declared static outside the body of a function can only be accessed by functions within the same module.
  - Both of the above are accurate
  - Neither of the above are accurate; static is used for function declarations
  - ANS(C)
* **Which of the following statements accurately describes the meaning of the declaration `int * const x;`**?
  - x is a constant pointer to an integer
  - x is a pointer to a constant integer
  - x is a constant integer value
  - None of the above; it's an invalid C declaration
  - ANS(A)
* **Which of the following items should generally be declared using C's volatile keyword?** :revolving_hearts:
  - A memory-mapped peripheral status register
  - A global variable used within an interrupt service routine
  - A global variable used by multiple tasks in a multi-threaded application
  - All of the above
  - ANS(D)
* **Which of the following code snippets can be used to reset the least-significant bit of x?**
  - `x & 0x01;`
  - `x & ~0x01;`
  - `x | ~0x01;`
  - `x &= ~0x01;`
  - ANS(D)
* **Which of the following is a correct way to write the value `0xAA55` to physical memory address `0x67A9`?**
  - `uint16_t * p = (uint16_t *) 0x67A9; p = 0xAA55;`
  - `uint16_t * p = (uint16_t *) 0xAA55; p = 0x67A9;`
  - `*(uint16_t * const) (0x67A9) = 0xAA55;`
  - `*(uint16_t * const) (0xAA55) = 0x67A9;`
  - ANS(C)


* **What will happen in the following code after the function foo() returns?**
  ```c++
  class base
  {
      public:
          base() { }
          ~base() { }
  };

  class derived : public base
  {
      private:
          int *p_pi_values;

      public:
          derived() : p_pi_values(new int[100]) {  }
          ~derived() { delete [] p_pi_values; }
  };

  void foo(void)
  {
      derived *p_derived = new derived();
      base *p_base = p_derived;

      // Do some other stuff here.

      delete p_base;
  }
  ```
  - The integer array is guaranteed to be properly deleted.
  - The integer array will not be properly deleted.
  - Nothing. This will not compile.
  - The behavior is undefined.
  - ANS(D)
* **In the following class, will the value of x be changed?**
  ```C++
  class special
  {
      private:
          int x;

      public:
          void print_x() const
          {
              cout << x << endl;
              ++x;
          }
  };
  ```
  - Yes. This compiles and runs no problem.
  - No. This will not compile.
  - No. The value will stay the same, but the code will compile.
  - It doesn't matter because this is a stupid question and nobody would ever do this
  - ANS(B)
* **What is considered the proper way to catch an exception?**
  - Catch by pointer:
  ```c++
  catch(my_exception *e)
  {
      // Handle exception.
  }
  ```
  - Catch by value:
  ```c++
  catch(my_exception e)
  {
      // Handle exception.
  }
  ```

  - Catch by reference:
  ```c++
  catch(my_exception &e)
  {
    // Handle exception.
  }
  ```
  - These are all equally conventional/common ways to catch an exception
  - ANS(B)

* **Which of the numbered items in main() is guaranteed to NOT result in dynamic memory allocation at runtime AFTER entering main?**
  ```c++
  #include <iostream>
  #include <vector>

  using namespace std;

  static vector<int> global_vector(100);

  int main(int argc, char *argv[])
  {
      string my_string = "Barr Group was here.";  // 1
      vector <int> local_vector;
      local_vector.push_back(1);               // 2
      global_vector[0] = 1;                    // 3
  }
  ```
  - 1 only
  - 2 only
  - 3 only
  - None. All items will most likely do dynamic memory allocation after entering main().
  - ANS(C)
* **What will the following code print?**
```c++
class base
{
    public:
        base()
        {
            cout << "base constructor" << endl;
        }

        virtual ~base()
        {
            cout << "base destructor" << endl;
        }

        virtual void print_something() const
        {
            cout << "base::print_something()" << endl;
        }
};

class derived1 : public base
{
    public:
        derived1()
        {
            cout << "derived1 constructor" << endl;
        }

        virtual ~derived1()
        {
            cout << "derived1 destructor" << endl;
        }

        virtual void print_something() const
        {
            cout << "derived1::print_something()" << endl;
        }
};

class derived2 : public derived1
{
    public:
        derived2()
        {
            cout << "derived2 constructor" << endl;
        }

        virtual ~derived2()
        {
            cout << "derived2 destructor" << endl;
        }

        virtual void print_something() const
        {
            derived1::print_something();
            cout << "derived2::print_something()" << endl;
        }
};

void main()
{
    derived2 my_derived2;
    my_derived2.print_something();
}

```
  -
    ```
    base constructor
    derived1 constructor
    derived2 constructor
    derived1::print_something()
    derived2::print_something()
    derived2 destructor
    derived1 destructor
    base destructor
    ```
  -
    ```
    base constructor
    derived1 constructor
    derived2 constructor
    derived1::print_something()
    derived1::print_something()
    derived2::print_something()
    derived2 destructor
    derived1 destructor
    base destructor
    ```
  -
    ```
    derived2 constructor
    derived1 constructor
    base constructor
    derived1::print_something()
    derived1::print_something()
    derived2::print_something()
    base destructor
    derived1 destructor
    derived2 destructor
    ```
  -
    ```
    derived2 constructor
    derived1 constructor
    base constructor
    derived1::print_something()
    derived2::print_something()
    base destructor
    derived1 destructor
    derived2 destructor
    ```
  - ANS(A)

* **What needs to be done to make this code segment run properly?**
  ```c++
  #include <iostream>
  #include <string.h>

  using namespace std;

  class copy_class
  {
      private:
          char *p_string;

      public:
          copy_class() : p_string(0) {}
          copy_class(const copy_class &rhs) { set_string(rhs.p_string); }

          ~copy_class() { delete [] p_string; }

          size_t set_string(const char *const copy_string)
          {
              size_t ret_len = strlen(copy_string);

              if(copy_string && ret_len > 0)
              {
                  size_t len = ret_len + 1;
                  p_string = new char[len];
                  strncpy(p_string, copy_string, len);
              }
              return ret_len;
          }

          const char *const get_string() const
          {
              return p_string;
          }

  };

  copy_class b;

  void test_copy()
  {
      copy_class a;
      a.set_string("Barr Group was here.");
      b = a;
  }

  int main(int argc, char *argv[])
  {
      test_copy();
      cout << b.get_string() << endl;
  }
  ```
  - Nothing. "Barr Group was here." will print just fine and there are no problems with this code (other than using a global variable).
  - Add a copy constructor.
  - Add a copy assignment operator (i.e., overload operator=).
  - Add a default constructor.
  - ANS(C)

* **Which of the following is a valid/proper memory allocation/deallocation pair?**
  - `char *a = new char[20]; delete a;`
  - `char a = new char[20]; delete a;`
  - `char *a = new char(20); delete [] a;`
  - `char *a = new char(20); delete a;`
  - ANS(D)
* **What is the correct way to cast p at the placeholder "???" in the following code?**
  ```c++
  #include <iostream>

  using namespace std;

  uint16_t hash(void *p)
  {
      uint32_t val = ???;
      return (uint16_t)(val ^ (val >> 16));
  }

  int main(int argc, char *argv[])
  {
      uint32_t a[20];

      for(uint32_t i = 0; i < 20; ++i)
      {
          a[i] = i;
          cout << hash(a + i) << endl;
      }
  }
  ```
  - `static_cast<uint32_t>(p)`
  - `dynamic_cast<uint32_t>(p)`
  - `reinterpret_cast<uint32_t>(p)`
  - `const_cast<uint32_t>(p)`
  - `ANS(C)`

### Introduction to the volatile keyword
* **volatile is a qualifier that is applied to a variable when it is declared. It tells the compiler that the value of the variable may change at any time-without any action being taken by the code the compiler finds nearby**
* **A variable should be declared volatile whenever its value could change unexpectedly.** :cupid::revolving_hearts:
* In practice, only three types of variables could change::heartpulse:
  - _**Memory-mapped peripheral registers**_
  - _**Global variables modified by an interrupt service routine**_
  - _**Global variables within a multi-threaded application**_
* more about volatile is [HERE](https://www.embedded.com/electronics-blogs/beginner-s-corner/4023801/Introduction-to-the-Volatile-Keyword)

### Interrupts
* An interrupt is a signal that requests the processor to temporarily suspend program
execution, in order to execute an interrupt routine.
* Advantages:
  - A very **short response time** to solicitations is achievable.
  - **Urgent operations** can be programmed **independently** from the main code.
