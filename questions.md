**Q1. Explain why calling this function would not swap two strings A and B.**

```C
void stringswap(char x[], char y[]){
    char temp[10] = x;
    x = y;
    y = temp;
}
int main(){
    char A[10]=”guna\0”, B[10]=”me\0”;
    stringswap(A,B);
    }
```

**Q2. What is wrong with the following code?**
```C
 {char *s1 = "Hello, "; char *s2 = "world!"; char *s3 = strcat(s1, s2);}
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
```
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
