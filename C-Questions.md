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
### SSG Interview- I
1. How the UE comes from idle to connected mode? when will bearer will setup? When will security check happens?
2. At what layer will the security happens? Does it happens at each layer?
3. What is IPSEC and at what layer it resides?
4. Suppose a UE is camped to one network. So it will have some TMSI and network will communicate with it using this TMSI. Now suppose a fake network finds the IMSI and send a paging message? what will UE do with this page?
5. If you have two core (two CPU), how will you execute the following program to increase the speed?
```c
 for (int i = 0; i < 1000; ++i)
   X[i] = X[i+1] +Y[i]; // X and Y are the arrays
//Hint , split the loops and execute each loop in two CPU. Now the problem is the shared data ( window is 1). Store it in some temp allocation
// what happens if we have
   X[i] = X[i+4] +Y[i]; // the window will be four and we need to save those value in the temp locations
```
6. Suppose you have 100 instructions and the pipeline is like bellow  
|F|D|R|E|W|  
 How many machine cycles will be needed to complete those instructions?
 7. Suppose an array has 1s and 0s in it. How will you sort it so that all zores will be a the at the left and ones will be at the right. How can you use inplace sorting here?
 8. Reserve link list from the middle of a singly link list. Return two headers.

### SSG Interview- II
1. Tell me about your background- I mean about your educations?
2. Tell me about your nature of work in your group.
3. what projects are you involved in?
4. What is LAF and how does it work? Who are the clients of it?
5. Which programming language are you comfortable with?
6. Tell me about the projects that you are unsuccessful and how did you make it success later?
7. Why do you want to change the group?
8. What is the motivation to join this group?
9. If you want to go and work on your previous project again want it to make better, which project do you want to choose and why?
9. How many numbers of `1s` are there in `int x = 24`? what is the worst and best running time average? Write a program for it.
8. Suppose you are given  a binary tree with distinct values (it is not balanced BST),a node(other than that of tree), and a value. Write a program to find the node with that value in that tree and replace that node with the given node? Discuss about the time and space complexity of the method you choose.
9. Do you know how to program in android?
10. Do you have any questions for me?  

### SSG more Questions
1. Given only a pointer to a node to be deleted in a singly linked list, how do you delete it?
### LTE Software Engineer
1. Explain software design pattern. What is singleton?
2. What is constant function?
3. Suppose for accessing database, mutex variable is used and error comes out to be member variables comes constant error. How to resolve it?
    - By using immutable
4. what is vector and map?
5. What is the difference between regular destructor and virtual destructor?
6. What is the software design technique that you have used when you made the EARFCN calculator?
7. What is access stratum security?
8. How does the UE knows the SIBs are being changed?
    - Network sends Broadcast message and UE will change it in the next modification period. Also see, SI-modification period.
9. What does the RRC message carries?
10. What is the flow of security messages in LTE? What is the flow of it?  

[https://codingforspeed.com/counting-the-number-of-leading-zeros-for-a-32-bit-integer-signed-or-unsigned/](https://codingforspeed.com/counting-the-number-of-leading-zeros-for-a-32-bit-integer-signed-or-unsigned/)
