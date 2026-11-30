# Operating Systems - Assignment 2

## Project Description

This project includes the code examples from Lab 5. It shows process creation, linking several C files, and loading a program.

## Files

- `process_creation.c`: Creates a child process with fork().
- `file1.c`: Has the `hello()` function.
- `file2.c`: Uses the `hello()` function.
- `simple_program.c`: Contains a basic C program.
- `makefile`: Builds all the C examples.
- `answers.txt`: Includes the explanations and answers.

## Requirements

- Ubuntu or another Linux distribution
- GCC compiler
- Make

## Compile

Open a terminal in the project folder and enter:

```bash
make
```

## Run

Use these commands to run the programs:

```bash
./process_creation
./output_program
./simple_program
```

## Check Shared Libraries

To view the shared libraries used by the program, run:

```bash
ldd simple_program
```

## Clean Generated Programs

To remove the generated programs, run:

```bash
make clean
```

## Author

Operating Systems - Assignment 2
