
# 1. Coding your first program

Here is the shortest C program. Type the word main, main is the primary function and starting point for all C programs and it's used in other programming languages as well. 
```c
main
```
Type an empty set of parentheses and then an empty set of braces or curly brackets. 
```c
main()
{

}
```
That's it, this code is called the dummy. It's the shortest C program and it does nothing but it's still a program. Run the program and there's no output. Nothing is shown here, the program does nothing, it's dumb. A more traditional C program, the first one shown to most students is a little bit more involved and you can modify this code to be that program. Start at the first line by typing a hash and then the word include and then an angle brackets type stdio.h in angle bracket and add a blank line. 
```c
#include <stdio.h>

main()
{

}
```
This is the include pre-processor directive. It tells the compiler to fetch the C code stored in the file, stdio.h the standard input output header file. Then for the main function type int, int means that this function returns a whole number or integer value back to the operating system. 
```c
#include <stdio.h>

int main()
{
 
}
```
Main, as I said earlier, is the starting point for all programs, the main function. This time however, the braces will not be empty. They will contain statements that provide C language directions to the computer, put them on a new line and type puts PUTS parentheses, double quote, and then a string hello world. 
```c
#include <stdio.h>
int main()
{
 puts("Hello World");
}
```
The puts function or puts string function has a string argument in parentheses, all statements in C end with a semicolon. It's like a period at the end of a sentence, but it's a semicolon, not a period. Type a blank line and then a new statement, return zero. The final statement in the main function is the return keyword, passing the main functions integer value zero back to the operating system. Traditionally, zero means, okay, semicolon, ensure that that closing curly bracket is there to end the main function and run. 
```c
#include <stdio.h>
int main()
{
 puts("Hello World");

 return 0;
}
```
There's the text, hello world. What you see here is a source code file. It's plain text, but this isn't the program. These are just the directions to create the program. You must compile and link. Then you run the program created, in this app these steps are all handled for you by clicking this button run and then you see the program's output down here, the text, hello world. You can put any string into the double quotes here to have the program output that text so I can change it to read something else, say goodbye cruel world, build and run again, and there's the new text output. 
```c
#include <stdio.h>
int main()
{
 puts("Goodbye Cruel World");

 return 0;
}
```
I think this is one of the fun parts about programming. The results are instant. Even when you make a mistake, the computer tells you about the problem, offering hints on how to fix it. 