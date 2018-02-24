**Q1. Explain why calling this function would not swap two strings A and B.**

```C
void stringswap(char x[], char y[]){
    char temp[10] = x;
    x = y;
    y = temp;
}
int main(){
    char A[10]="guna\0", B[10]="me\0";
    stringswap(A,B);
    }
```
**A1**
The initialization `char temp[10] = x;` is illegal. Note from the note from pointers and arrays that array name is not a varaible. You can't assign values to this or increment this. Instead `char *temp =x` is valid. But this also doesn't solve the problem. For example the following also doesn't work. why??

```C
void stringswap(char x[], char y[]){
    char *temp = x;
    x = y;
    y = temp;
}
int main(){
    char A[10]="guna\0", B[10]="me\0";
    stringswap(A,B);
    }
```
This is because the pointer varaibles, x, y and temp are all local varaibles and they are not changing the contents of the values that the arrays A and B are holding. So order to make this work, you need to go to the memroy location itself and need to modify the contents. **Is the following one is correct?**
```C
#include <stdio.h>

void stringswap(char x[], char y[]){
    char *temp;
    while(*x){
      *temp = *x;
      x++;
      temp++;
      printf("%c\n",*x);
    }

}
int main(){
    char A[10]="guna", B[10]="me";
    stringswap(A,B);
    puts(A);
    puts(B);

    }
```
The above program compiles but it will throw out the runtime error why?? This is because, we declared temp as an char pointer but memory has not be allocated for this temp variable to point to. We don't have any placeholder to copy the values to. :punch:  So, following is the right way
```C
#include <stdio.h>

void stringswap(char x[], char y[]){
    //puts(x);
    char *temp = (char*)malloc(10*sizeof(char));  //malloc gives  the void *. we need to typecast it before using
    char *temp1 = temp;
    char * x1 = x;
    char * y1 =y;
    while(*temp++ = *x++);  
    while(*x1++ = *y++);
    temp = temp1;
    while(*y1++ = *temp++);
    free(temp1);


}
int main(){
    char A[10]="gune", B[3]="me";

  //  puts(A);
  puts(A);
  puts(B);
  stringswap(A,B);
    puts(A);
    puts(B);


    }

```
Note that the following program also doesn't work because str1 and str2 inside the function swap are local varaibles. Changing the content of this varaible doesn't help outside that function.
```C
#include<stdio.h>
void swap(char *str1, char *str2)
{
  char *temp = str1;
  str1 = str2;
  str2 = temp;
}  

int main()
{
  char *str1 = "geeks";
  char *str2 = "forgeeks";
  swap(str1, str2);
  printf("str1 is %s, str2 is %s", str1, str2);
  getchar();
  return 0;
}
```
```C
/*this program works when A and B are char paointer to the string constant.
it doesn't work when A and B are arrays */
#include <stdio.h>

void stringswap(char **x, char **y){
    //puts(x);
  char *temp;
  temp = *x;
  *x = *y;
  *y= temp;


}
int main(){
    char *A="gune";
    char *B="me";
    //*(A+1) = "s";

  puts(A);
  puts(B);
  stringswap(&A,&B);
    puts(A);
    puts(B);


    }

```
**Q2. What is wrong with the following code?**
```C
 {char *s1 = "Hello, "; char *s2 = "world!"; char *s3 = strcat(s1, s2);}
```
**A2**
Note that the declaration for the strcat is as Below
```C
char *strcat(char *dest, const char *src);
```
i.e the strcat will concatenate src to destination. So dest should be in the writeable
part of the memory. Note that `char *s1 = "Hellow";` which is string constant, resides in the read-only memory segment. So
that why this doesn't work. If you make S1 as an array, it should work. For exaple the following works. So You need a real array of char, or some malloc'ed memory
        `char *s1 = (char *)malloc(512);` . The malloc'ed space should be sufficienct for both s1 and s2.
```C
#include <stdio.h>
#include <string.h>

int main ()
{
   char src[50], dest[50];

   strcpy(src,  "This is source");
   strcpy(dest, "This is destination");

   strcat(dest, src);

   printf("Final destination string : |%s|", dest);

   return(0);
}
```
**Q3.  What happens with this code? Please explain**

```C
char* s = "guna\0";
char buffer[20];
printf("%s is of length %d\n",s, strlen(s));
strcpy(s, buffer); // strcpy(dest,source)

```

**Q4. Why is this function is bad? Find all problems you can think of.**
```C
char* badfunction(int n){
 char A[n];
 strncpy(A,”ghfhhfhhhfhhfdfasfff”,n);
 return A;
 }
```

**Q5. Explain why calling this function would not swap two integers A and B.**
```C
void intswap(int x, int y){
int temp = x;
x = y;
y = temp;
}
int main(){
int A=10, B=20;
intswap(A,B);
}
```

**Q6. What is the output of the following. If there are errors please state the error type.**
```C
void Question9() {
char *string, *x;
string = (char *)malloc(20*sizeof(char));
strcpy(string, "Hello World.");
x=string;
for( ; *x != '\0'; x++) {
 printf("%c", *x);
}
printf("\n");
}
```

**Q7. What happens if `*ptr++` is written instead of `(*ptr)++` ?**


**Q8. Consider the following function.**
```C
int foo(char* s){
 char* tmp=s;
 while (*tmp++ != ‘\0’);
 return (tmp-s);
}
```
What does it return?

**Q9. Write a C function swap that takes the name of a 2D array,
num rows, num columns, and two values i and j and swap the
two rows i and j. All error checking must be done.**

```C
int swap(int M[m][n], int I, int j){



}
```

**Q10. Consider the following code.**
```C
int* A = malloc(4*n);
int *B = A;
free(B);
```
**does this free the original memory?**


**Q11. Write a program that allocates dynamic memory
required for n integers**
```c
#include <stdlib.h>
int* A = NULL;
if ((A = malloc(sizeof(int)*n)) != NULL)
 {
 for (i=0;i<n;i++)
    *(A+i) = 0; // you can replace *(A+i) by A[i] if you wish
 }
else
  { printf("malloc failed: Exiting Program!\n\n");
    exit( EXIT_FAILURE );
 }
```
**Q12. Which of the following code is incorrect or correct and why?**
```c
int* f1(int *p) {
    *p = 42;
    return p;
} // This code is correct;
char* f2() {
    char p[] = "Hello";
    return p;
} // Incorrect!
```
Explanation: An array `p` is created on the stack for the correct size to hold `H,e,l,l,o,` and a null byte i.e. (6) bytes. This array is stored on the stack and is invalid after we return from f2.

```c
char* f3() {
    char *p = "Hello";
    return p;
} // OK
```
Explanation: `p` is a pointer. It holds the address of the **string constant**. The string constant is unchanged and valid even after `f3` returns.

```c
char* f4() {
    static char p[] = "Hello";
    return p;
} // OK
```
Explanation: The array is static meaning it exists for the lifetime of the process (static variables are not on the heap or the stack).
