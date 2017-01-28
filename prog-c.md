# Contents
*  [How to install GCC in window:](#how-to-install-gcc-in-window)
*  [MIT open courseware](#mit-open-courseware)
*  [embedded C FAQ](#embedded-c-faq)
<<<<<<< HEAD
*  [Data structure](#data-structure)
=======
>>>>>>> 87c657e0f6b65e318c8ffe0ecdd5f80d4b291d61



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



##Data structure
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



https://www.youtube.com/watch?v=NinWEPPrkDQ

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
