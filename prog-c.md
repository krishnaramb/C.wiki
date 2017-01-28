# Contents
*  [How to install GCC in window:](#how-to-install-gcc-in-window)
*  [MIT open courseware](#mit-open-courseware)
*  [embedded C FAQ](#embedded-c-faq)
*  [Data structure](#data-structure)
*  [Pointers](#pointers)
*  [Linked list](#linked-list)


##How to install GCC in window
 * Download GCC compiler for window from http://nuwen.net/mingw.html, in Unix it might already been installed
 * After installing go the the folder  MinGW from command prompt  and run set_distro_paths.bat
 * Now you can compile your program using : gcc sample.c -Wall -std=c99 -Wextra -pedantic -o sample
 * -0 option gives the exe file in the file name you want instead of historic a.exe file (default)

##MIT open courseware
Finish this course by 

http://www.embedded.com/electrical-engineer-community/general/4402974/Free-MIT-online-C-programming-course

http://search.mit.edu/search?site=ocw&client=mit&getfields=*&output=xml_no_dtd&proxystylesheet=http%3A%2F%2Focw.mit.edu%2Fsearch%2Fgoogle-ocw.xsl&requiredfields=WT%252Ecg_s%3ACourse+Home%7CWT%252Ecg_s%3AResource+Home&sectionlimit=WT%252Ecg_s%3ACourse+Home%7CWT%252Ecg_s%3AResource+Home&as_dt=i&oe=utf-8&departmentName=web&filter=0&courseName=&q=programming+in+C&btnG.x=0&btnG.y=0

http://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-088-introduction-to-c-memory-management-and-c-object-oriented-programming-january-iap-2010/lecture-notes/MIT6_088IAP10_lec01.pdf





##Embedded C FAQ

http://www.rmbconsulting.us/a-c-test-the-0x10-best-questions-for-would-be-embedded-programmers

http://tech-books-pdf.googlecode.com/git/c/Interview%20questions.pdf

Write a program in C for the digital filter implementation? Eg. Write a code for the implementation of a transfer function?

https://qualcomm.pathgather.com/content/embedded-systems-i-o-part-1


Write an algorithm to find any number is the sorted rotated array?

Find the Mininum value in the sorted rotated arrary? i.e find the pivot point?
* Hint: Use binary search algorithm

http://www.csit.parkland.edu/~mbrandyberry/CS1Java/Lessons/Lesson27/BinarySearch.htm


*This is best one for the C programming interview questions:*
http://embeddedworldbyvenkynaidu.blogspot.com/2013/12/c-language-interview-questions-and.html


	Ø Storage types in C
	Ø Static, extern automatic variable and functions
	Ø Const qualifiers
	Ø Read the above link for more keywords
	
	

Read this https://www.quora.com/What-are-examples-of-questions-that-may-be-asked-in-an-interview-focused-on-embedded-systems-programming-in-C … so imp for interview question in C. Read the comments of each  and follow the links they give like http://tech-books-pdf.googlecode.com/git/c/Interview%20questions.pdf
		
	

	
*  What is the diff bet process and thread?
*  Grt question in C asked in Apple for software engineers?
Please review it?
https://www.glassdoor.com/Interview/Apple-Cellular-Protocol-Stack-Engineer-Interview-Questions-EI_IE1138.0,5_KO6,38.htm


Asked to design an elevator?
https://www.glassdoor.com/Interview/How-would-you-design-an-elevator-system-Follow-up-is-there-any-problems-from-a-embedded-system-point-of-view-you-shou-QTN_701558.htm
	
https://www.glassdoor.com/Interview/Qualcomm-Embedded-Software-Engineer-Interview-Questions-EI_IE640.0,8_KO9,35.htm--> Q was among the list of names given how would you omit duplicate one with the efficient algo?
Given a list from 1 to 100, name all the different ways you can determine if there are duplicates. Which is the most efficient? 
	
From <https://www.glassdoor.com/Interview/Qualcomm-Embedded-Software-Engineer-Interview-Questions-EI_IE640.0,8_KO9,35.htm> 

Read the below for storage class of a variable and how the program behaves while variables are stored in data segment (read only), stack (writable), heap(writable). Read the examples and also the comments:
http://www.geeksforgeeks.org/storage-for-strings-in-c/


a. What is the difference between printf() and sprintf() ?
Ans: Sprintf writes a data to the char array while printf writes the data to the standard output devices
Eg. 
```C++
	#include <stdio.h>
    #include <math.h>
	int main()
        {
         char str[80];
		 sprintf(str, "Value of Pi = %f", M_PI);
         puts(str);
         return(0);
        }
	
	//Output:  
	//Value of Pi = 3.141593
	//So sprintf sends a formatted output the char pointer or char array
```
Q.
Debug why the below mentioned code goes into an infinite loop
```C++
int a[10]; int i; for(i=0;i<=10;i++) { a[i]=0; } 
int a[10];
int i;

for(i=0;i<=10;i++)
{
    a[i]=0;
}
```
---> this is all due to stack -- v.v.v. imp ( stack overflow for a and it overrides the content of i)

-->  a and i and are automatic variables hence stored in stack

From <https://www.glassdoor.com/Interview/Debug-why-the-below-mentioned-code-goes-into-an-infinite-loop-int-a-10-int-i-for-i-0-i-10-i-a-i-0-QTN_425376.htm> 


From <https://www.glassdoor.com/Interview/Debug-why-the-below-mentioned-code-goes-into-an-infinite-loop-int-a-10-int-i-for-i-0-i-10-i-a-i-0-QTN_425376.htm> 




	
	
		

This is best one for the C programming interview questions:
http://embeddedworldbyvenkynaidu.blogspot.com/2013/12/c-language-interview-questions-and.html


	Ø Storage types in C
	Ø Static, extern automatic variable and functions
	Ø Const qualifiers
	Ø Read the above link for more keywords
	

##Data Structure
a. Algorithm to find a given string has unique characters or not? And also analyses its complexity? If you are given a flexibility of choosing a data structure, which data structure you will choose and why?
	1. Create an int array [0-255], one for each character index, initialised to zero.
	2. Loop through each character in the string and increment the respective array position for that character
	3. If the array position already contains a 1, then that character has already been encountered. Result => Not unique.
	4. If you reach the end of the string with no occurrence of (3), Result => the string is unique.
	
	From <http://stackoverflow.com/questions/4987863/determine-if-a-string-has-all-unique-characters> 
	
	Complexity in time: 0(n) and space complexity 0(n)
b. Sorting the string and checking for each the next one:
Complexity: O(n)log(n)
c. Using data structure: you can use HashSet


1. Implement printf function without using the standard library func:
	http://www.firmcodes.com/write-printf-function-c/
	



q. How to slice a string in C ? It is very imp?
http://blog.ablepear.com/2010/09/objective-c-tuesdays-slicing-and-dicing.html


q. GeeksforGeeks --> imp

q. Write a C function print(n) that takes a long int number n as argument, and prints it on console. The only allowed library function is putchar(), no other function like itoa() or printf() is allowed. Use of loops is also not allowed.

From <http://www.geeksforgeeks.org/print-long-int-number-c-using-putchar/> 



##Pointers

http://www.c4learn.com/c-programming/c-null-pointer/
http://pweb.netcom.com/~tjensen/ptr/cpoint.html

1. Pointers (what is the precedence (*Ptr++)--> refer to programming in C by Danish Ritchee



##Linked List

*How to find where a link list is circular or not?*

Can we do better than this solution? Well, yes there is a better solution – although it is very difficult to have come up with unless you were given some sort of hint. Suppose we had 2 pointers instead of just one. Then what we could do is advance the pointers at different speeds.
What happens if we advance 2 pointers at different speeds – so that one pointer is traversing the list faster than the other pointer? So, we can have one slower pointer just going through every item in the linked list, and the other faster pointer traversing every other item in the linked list. In an acyclic (non-circular) list, the faster pointer will eventually hit a null pointer. But in a circular list, the faster pointer will eventually catch up to the slower pointer because the pointers are going in a circle. Take a few seconds and think about that to make sure it makes sense to you – just imagine 2 pointers going in a circle, one faster and one slower. The faster one will eventually catch up to the slower one if it’s moving at twice the speed. Or, imagine two runners on a small circular jogging track – the faster runner will eventually cross the slower jogger again, and be one lap ahead (assuming of course that they jog log enough for this to happen) of the slower jogger. So, this is another solution, and here is the pseudocode for this problem:

From <http://www.programmerinterview.com/index.php/data-structures/how-to-find-if-a-linked-list-is-circular-or-has-a-cycle-or-it-ends/> 

```C++
bool findCircular(Node *head)
{
   Node *slower, * faster;
   slower = head;
   faster = head->next; //start faster one node ahead
   while(true) {
   
     // if the faster pointer encounters a NULL element
     if( !faster || !faster->next)
       return false;
    //if faster pointer ever equals slower or faster's next
    //pointer is ever equal to slow then it's a circular list
     else if (faster == slower || faster->next == slower)
        return true;
     else{
       // advance the pointers
        slower = slower->next;
        faster = faster->next->next;
      }
   }
}
```

From <http://www.programmerinterview.com/index.php/data-structures/how-to-find-if-a-linked-list-is-circular-or-has-a-cycle-or-it-ends/> 




http://www.programmerinterview.com/index.php/data-structures/how-to-find-if-a-linked-list-is-circular-or-has-a-cycle-or-it-ends/


http://learningarsenal.info/index.php/2015/08/24/detecting-start-of-a-loop-in-singly-linked-list/
