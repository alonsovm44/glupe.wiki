# Yori features by devs for devs.

# TECHNICAL FEATURES OF YORI THAT ARE NICE TO KNOW

## Universal text file input
Yori supports any text file WITH VALID LOGIC for input. e.g:
`$ yori myidea.txt -o myapp.exe `
`$ yori myscript.py -o app.exe`
it will look for program instructions in the file and will transpile the provided logic to a target language (like C++) and compile with its compiler (assuming it is installed) in a native binary executable or script if it is an interpreted language.

## Yori as transpiler
You can use `-t` flag to tell Yori you *do not want an executable* file output, only the source. Use it like this
`$ yori input.py -o output.c -t`
This keeps automatically the ouput source code, in this case, C, from the python file. 

## Yori config
`yori config see` will output this 
```bash
--- YORI CONFIGURATION ---
  Max Retries: 10
[CLOUD]
  Protocol : openai
  Model    : gpt-4o
  URL      : https://apifreellm.com/api/v1/chat
  API Key  : apf...h8y

[LOCAL]
  Model    : qwen2.5-coder:3b
  URL      : http://localhost:11434/api/generate
--------------------------
```
If you need help to see how to use config type `yori config` it should output this
```bash
Usage: yori config <key> <value>
       yori config see
       yori config model-local (Interactive selection)

Keys:
  api-key         : Set Cloud API Key
  max-retries     : Set Max Retries (Default: 15)
  cloud-protocol  : Set protocol ('openai', 'google', 'ollama')
  model-cloud     : Set Cloud Model ID
  url-cloud       : Set Cloud API URL
  model-local     : Set Local Model ID
  url-local       : Set Local API URL
```
## configure models in cloud and local
`yori config model-cloud <model name>`
e.g 
`yori config model-cloud gemini-1.5-flash`
`yori config model-cloud gpt-4o`

To configure the local model you can type
`yori config model-local` it will open an interactive menu
```bash
[INFO] Scanning for local Ollama models...

--- Installed Local Models ---
1. qwen2.5-coder:3b
2. qwen2.5-coder:7b

Select model number (or 0 to cancel): 1
```
This sets qwen2.5-coder:3b as default local model

## Semantic code injection 
You can scaffold and prototype fast with Yori, describe your project in text files and let Yori build your project for you. 
Example project architecture

```text
COM{ 
  YORI PROJECT: Math Utils Library
  TARGET: C++
  MODE: Make
}

INTENT: "Create a reusable math library and a program that uses it"

COM= ESTRUCTURA DEL PROYECTO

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