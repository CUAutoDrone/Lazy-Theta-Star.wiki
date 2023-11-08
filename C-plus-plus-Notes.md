### C++!

#include < iostream >
- header file library
- needed in order to use inputs and outputs

using namespace std;
- needed to use names for objects and variables from the standard library

int main(){
return 0;
}

Print text:

cout << "Hello World";

cout << "I am " << myAge << " years old.";
- does not add a new line -- must include \n

// Comment

/*

Comments

*/

Variable Key Words: int, float, double, char, string, bool
- float up to 6-7 decimal places
- double up to 15
- char in '' single quotes
- string in "" double quotes: needs #include <string>; an object

Syntax: (same as Java)

type variableName = value;

int x = 5, y = 6, z = 50;
- declare more than one at once

int x, y, z;

x = y = z = 50;

- assign more than one at once


const int minutesPerHour = 60;
- const makes unchangeable and read-only

Get user input from keyboard:

int x;

cout << "Type a number: ";

cin >> x;


Arithmetic operators:
- Increment: ++x
- Decrement: --x


str1.append(str2);
- concatenation

str.length() & str.size() are the same

str[i] = 'J'
- changes character at i index to J

cout >> "\"\'\\"; // would print "'\

to take input of a string: getline (cin, fullName);


Math library!

#include < cmath >

cout << sqrt(64); 
cout << log(2);
cout << round(2.6);
etc.


If/else syntax is same as Java

Need {} around everything

variable = (condition) ? expressionTrue : expressionFalse;
- ternary operator






