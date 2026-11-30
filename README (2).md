# Operating Systems - Assignment 2

## Project Description

This project includes the code examples from Lab 5. It shows how to
create a process, link more than one C file, and load a program.

## Files

-   `process_creation.c`: Creates a child process with fork().
-   `file1.c`: Includes the hello() function.
-   `file2.c`: Uses the hello() function.
-   `simple_program.c`: Contains a basic C program.
-   `makefile`: Builds all the C examples.
-   `answers.txt`: Includes the explanations and answers.

## Requirements

-   Ubuntu or Linux
-   GCC compiler
-   Make

## How to Compile

Open the terminal inside the project folder and enter:

``` bash
make
```

## How to Run

Run each program with these commands:

``` bash
./process_creation
./output_program
./simple_program
```

## Check Shared Libraries

To see which shared libraries the program uses, enter:

``` bash
ldd simple_program
```

## Author

Operating Systems - Assignment 2
