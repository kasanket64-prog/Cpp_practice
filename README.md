# C++ practice

A small collection of C++ programming exercises. The current repository contains an introductory loop and function example, `ifelse1.cpp`.

## Usage

Install a C++ compiler and build the example:

```sh
g++ -std=c++17 ifelse1.cpp -o ifelse1
./ifelse1
```

On Windows, run the compiled executable in PowerShell. Prefer rebuilding from source over running the committed binary.

This is a practice repository, not a packaged application. The example has not been independently compiled during this documentation update.

## Example behavior

The file name is historical: the current source demonstrates a for loop and a separate function, not an if/else statement. The loop prints the integers 0 through 4, then calls hello().

Expected output derived from the source:

```text
the output is : 0
the output is : 1
the output is : 2
the output is : 3
the output is : 4
hello world
```

Concepts: loop initialization, condition and increment; console output; function declaration and invocation. This expected output has not been independently executed.
