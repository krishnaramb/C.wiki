### Bikash's C Questions:
1. write a program to count the leading zeros for an integer? Remember an integer is 2 byte long.
2. write a program to find if the link-list is circular or not?
3. what is extern variable?
4. write a function to concatenate two strings? If you use malloc, what is the advantages and disadvantages that can come using malloc?
5. what is static variable?
6. write a program to print string given by user? if you use gets() function, explain how this function works?
7. How does the variable get stored in memory? Show the memory diagram.
8. In structure and union how memory assignment is done? explain.
9. what is void pointer and what is its use?
10. what is the volatile variable? How can you use it?
11. Using bitwise operator, how will you count the number of 1's or 0's in a string?
12. What is virtual function? How and when it is used? Explain with example.
13. what is the different between const pointer and const integer in `cosnt int * cosnt ptr = &x;`?
14. write a program to find out the first non-repeating character in a string?
15. what are the security vulnerability when you make use of strcpy function from string.h?
16. A program was given where a pointer is declared and passed to a function. The function's return type is void. It will do sth to the ptr passed. Does this result reflects on the main program? Fix the program if not with keeping void return type.

### Hints:
1. <001100101> ==> there are two leading zeros here.

```C
unsigned leading_zero_counting(int x)
{
  int total_bits = sizeof(x) * CHAR_BIT; // number of bits in a byte or char
 //is different
 int count = 0;
 while (x)
 {
   x = x>>1;
   count++;
 }
 return total_bits- count;
}
```

[https://codingforspeed.com/counting-the-number-of-leading-zeros-for-a-32-bit-integer-signed-or-unsigned/](https://codingforspeed.com/counting-the-number-of-leading-zeros-for-a-32-bit-integer-signed-or-unsigned/)
