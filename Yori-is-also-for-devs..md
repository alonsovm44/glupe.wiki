# Glupe features overview by devs for devs.

# TECHNICAL FEATURES OF GLUPE THAT ARE NICE TO KNOW

## Universal text file input
Glupe supports any text file WITH VALID LOGIC for input. e.g:
`$ glupe myidea.txt -o myapp.exe `
`$ glupe myscript.py -o app.exe`
it will look for program instructions in the file and will transpile the provided logic to a target language (like C++) and compile with its compiler (assuming it is installed) in a native binary executable or script if it is an interpreted language.

## Glupe as transpiler
You can use `-t` flag to tell Yori you *do not want an executable* file output, only the source. Use it like this
`$ glupe input.py -o output.c -t`
This keeps automatically the ouput source code, in this case, C, from the python file. 

## Semantic code injection 
Semantic code injection (SCI) is a method by which natural language instructions can be embedded in a hard syntax language codebase as executable instructions. 

## Rapid prototyping (a 3D printer for software)
You can scaffold and prototype fast with Glupe, describe your project image in text files (.txt, .glp) and let Glupe build your project for you. 
Example project architecture

```text
COM{ 
  GLUPE PROJECT: Math Utils Library
  TARGET: C++
  MODE: Make
}

INTENT: "Create a reusable math library and a program that uses it"

COM= PROJECT STRUCTURE

COM= 1. Header Definition
COM= The interface of our library
EXPORT: "include/math_utils.hpp"
 $${
   Define a namespace 'math_utils'
   Declare two functions:
   1. int factorial(int n)
   2. bool is_prime(int n)
}$$ 
EXPORT: END
COM= 2. Implementation
COM= The source code for the library
EXPORT: "src/math_utils.cpp"
 $${
   Implement the functions declared in math_utils.hpp
   HINT: Use <cmath> if needed
}$$ 
EXPORT: END
COM= 3. Main Application
COM= A console app that tests the library
EXPORT: "src/main.cpp"
 $${
   Include "math_utils.hpp"
   In main():
   1. Print the factorial of 5
   2. Print if 17 is a prime number
}$$
EXPORT: END
COM=4. Build Script
COM=Compile the library and link it with main
EXPORT: "Makefile"
 $${
    Targets: all, clean
    Compile math_utils.cpp to math_utils.o
    Compile main.cpp to main.o
    Link them to 'math_app'
}$$ 
EXPORT: END

```