### C++!

`#include <iostream>`
- header file library
- needed in order to use inputs and outputs

`using namespace std;`
- needed to use names for objects and variables from the standard library

`int main(){`
`return 0;`
`}`

Print text:

`cout << "Hello World";`
`cout << "I am " << myAge << " years old.";`
- does not add a new line -- must include \n

`// Comment`

`/*`
`Comments`
`*/`

Variable Key Words: int, float, double, char, string, bool
- float up to 6-7 decimal places
- double up to 15
- char in '' single quotes
- string in "" double quotes: needs #include <string>; an object

Syntax: (same as Java)

`type variableName = value;`

`int x = 5, y = 6, z = 50;`
- declare more than one at once

`int x, y, z;`
`x = y = z = 50;`
- assign more than one at once

`const int minutesPerHour = 60;`
- const makes unchangeable and read-only


Get user input from keyboard:

`int x;`
`cout << "Type a number: ";`
`cin >> x;`


Arithmetic operators:
- Increment: `++x`
- Decrement: `--x`


`str1.append(str2);`
- concatenation

`str.length()` & `str.size()` are the same

`str[i] = 'J'`
- changes character at i index to J

`cout >> "\"\'\\"; `// would print "'\

to take input of a string: `getline (cin, fullName);`


Math library!

`#include <cmath>`

`cout << sqrt(64); `
`cout << log(2);`
`cout << round(2.6);`
etc.


If/else syntax is same as Java

Need {} around everything

`variable = (condition) ? expressionTrue : expressionFalse;`
- ternary operator

Switch operator
- similar to case in Verilog

`int day = 2;`
`switch (day) {`
  `case 1:`
    `cout << "Monday";`
    `break;`
  `case 2:`
    `cout << "Tuesday";`
    `break;`
  `default:`
    `cout << "Not Monday or Tuesday";`
`}`
    

While Loops
- can do regular while loop like in Java or a Do/While Loop

do {
  // code block to be executed
}
while (condition);

- will do the code block at least once no matter what because checks condition after running the code

For loops
- regular for loop syntax from Java or can use For-each loop for arrays

`for (type variableName : arrayName) {`
  `// code block to be executed`
`}`

`break;` can be used to get out of loops.
`continue;` can be used to keep going in a loop -- often used to skip a value.

Arrays
- work the same as Java
`string cars[5] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};`
`string cars[] = {"Volvo", "BMW", "Ford", "Mazda", "Tesla"};`
- use SizeOf() to determine size of array, but must divide by size of data type
`int getArrayLength = sizeof(myNumbers) / sizeof(int);`

Structure `struct`
- an array that can have multiple variable types

`struct {             // Structure declaration`
  `int myNum;         // Member (int variable)`
  `string myString;   // Member (string variable)`
`} myStructure;       // Structure variable: can put multiple separated by commas to make more than one`

- use dot syntax to access members of a structure
`myStructure.myNum = 1;`
`myStructure.myString = "Hello World!";`

- can also name it in the first line `struct myDataStruct {` and then make instances of the struct, treating it like a data type

References:
`string food = "Pizza";`
`string &meal = food;`
- because of the reference, both will return "Pizza"
- the & operator can also be used to get the memory address of a variable (where it's stored)

Pointer
`string* ptr = &food;    // A pointer variable, with the name ptr, that stores the address of food`
- pointers hold the variable's memory address
- can output the value of the variable by writing `*ptr` : acts as a dereference operator

Functions are same as Java

Classes:
- `class MyClass {       // The class`
  `public:             // Access specifier`
    `int myNum;        // Attribute (int variable)`
    `string myString;  // Attribute (string variable)`
`};`
- has an access specifier
- end class def with semicolon
- To inherit from a class, use the : symbol. `class Car: public Vehicle`
- protected access specifier is similar to private, but it can also be accessed in the inherited class

Files
- ofstream -- Creates and writes to files
- ifstream -- Reads from files
- fstream -- A combination of ofstream and ifstream: creates, reads, and writes to files
- include `#include <iostream>` and `#include <fstream>` to use fstream file library

Create and Write to File

`int main() {`
  `// Create and open a text file`
  `ofstream MyFile("filename.txt");`

  `// Write to the file`
  `MyFile << "Files can be tricky, but it is fun enough!";`

  `// Close the file`
  `MyFile.close();`
`}`

Read File

`// Read from the text file`
`ifstream MyReadFile("filename.txt");`

`// Use a while loop together with the getline() function to read the file line by line`
`while (getline (MyReadFile, myText)) {`
  `// Output the text from the file`
  `cout << myText;`
`}`

`// Close the file`
`MyReadFile.close();`










