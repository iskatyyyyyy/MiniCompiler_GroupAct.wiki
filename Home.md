Welcome to the MiniCompiler_GroupAct wiki!

 Operators
- Arithmetic
+,   -,   *,   /,   %
- Relational
==,  !=,  >,  <,  >=,  <=
- Logical
&&,  ||,  !
- Assignment
=, +=, -=, *=, /=, %=
- Increment/Decrement
++, --
- Bitwise
&, |, ^, ~, <<, >>

Keywords
auto, break, case, char, const, continue, default, do, double, else, enum, extern, float, for, goto, if, int, long, register, return, short, signed, sizeof, static, struct, switch, typedef, union, unsigned, void, volatile, while

Control flow statements
- if-else statements
if (condition) {
    // code
} else {
    // code
}
- switch-case statements
switch (expression) {
    case value:
        // code
        break;
    default:
        // code
}
- for loop
for (int i = 0; i < n; i++) {
    // code
}
- while loop
while (condition) {
    // code
}

- do-while loop
do {
    // code
} while (condition);

 Function Declaration
// Declaration 
int add(int a, int b);

// Definition
int add(int a, int b) {
    return a + b;
}
 
 Array Declaration
type array_name[size]; 
Ex. int arr[ ]

 Array Access
array_name[index];
Ex. arr [ 0 ] = 5

Pointer Declaration
 int *ptr
Pointer Initialization 
 pointer_name = &variable_name;
 int num = 5;
 int *ptr = &num;

 Basic Data Types
int, float, double, char, void

 Basic Format Specifiers
%d or %i, %f or %F, %lf, %c, %s

Modifiers
 Short
#include <stdio.h>
int main() {
    int a;
  
    // Modify the int using short
    short int b;

    printf("Size of int: %d\n", sizeof(a));  
    printf("Size of short int: %hd", sizeof(b));
    return 0;
}

 Long
#include <stdio.h>
int main(){
    
  	// Defining variables with long
    int num;
    long int long_num;
    long long int long_long_num;

    double dub_num;
    long double long_dub_num;

    printf("num: %d", sizeof(num));
    printf("\nlong_num: %d", sizeof(long_num));
    printf("\nlong_long_num: %d",
           sizeof(long_long_num));
    printf("\ndub_num: %d", sizeof(dub_num));
    printf("\nlong_dub_num: %d",
           sizeof(long_dub_num));

    return 0;
}

 Signed
#include <stdio.h>
int main() {
  
    // Maximum value for unsigned int (32-bit system)
    unsigned int n1 = 4294967296;          
  
    // Larger value stored in unsigned long int
    unsigned long int n2 = 4294967296;     

    printf("Unsigned int (n1): %u\n", n1); 
    printf("Unsigned long int (n2): %lu\n", n2);
    return 0;
}

 Unsigned
#include <stdio.h>
int main(){

    int n1 = 248;
    signed int n2 = 23124;

    printf("%d", sizeof(n1));
    printf("\n%u", sizeof(n2));

    return 0;
}

Type Aliases
- Typedef

 Pointers
Declaration: int *ptr;
Dereferencing: *ptr
Address-of: &x
Null Pointer: NULL
Pointer to Pointer: int **pptr;

 Arrays and Strings
Arrays: int arr[ ];
Strings: char str[ ] = "Hello";
Multi-dimensional arrays: int matrix[ ][ ];

 Input and Output
printf(), scanf() — from <stdio.h>
puts(), gets() — string input/output
fopen(), fread(), fwrite(), fclose() — file I/O

 Storage Classes
auto, register, static, extern

 Header Files
Standard headers: <stdio.h>, <stdlib.h>, <string.h>, <math.h>, <ctype.h>, <stdbool.h>, etc.
User-defined headers: #include "myheader.h"

 Qualifiers
- const, volatile
