# Menu-Driven Calculator Using C

## Mini Project -- 26GE005 Problem Solving Using C

A simple console-based calculator developed in the C programming
language. The program allows users to perform basic arithmetic
operations through a menu and continues running until the user selects
the exit option.

## Project Details

-   **Project title:** Menu-Driven Calculator Using C
-   **Course:** 26GE005 -- Problem Solving Using C
-   **Department:** Artificial Intelligence and Data Science
-   **Institution:** Bannari Amman Institute of Technology,
    Sathyamangalam
-   **Course faculty:** Dr. SUBBULAKSHMI M

## Team Members

  No.   Student Name         Register Number
  ----- -------------------- -----------------
  1     KAVISHREE M P        7376262AD230
  2     KEERTHI PADMASRI B   7376262AD233
  3     KARKEE L             7376262AD221

## Features

The calculator supports:

1.  Addition
2.  Subtraction
3.  Multiplication
4.  Division
5.  Modulus (integer operands)
6.  Exit

It also displays an error message for an invalid menu choice and
prevents division or modulus by zero.

## C Concepts Used

-   Variables and data types
-   Arithmetic operators (`+`, `-`, `*`, `/`, `%`)
-   `switch` statement
-   `if-else` decision making
-   `do-while` loop
-   Standard input and output using `scanf()` and `printf()`

## Requirements

-   A computer running Windows, Linux or macOS
-   A C compiler such as GCC
-   A text editor or IDE such as VS Code or Code::Blocks

## Files in This Repository

Add the following files to the repository before submitting:

``` text
Menu-Driven-Calculator/
├── calculator.c
├── README.md
└── screenshots/
    ├── menu.png
    ├── calculation.png
    └── output.png
```

`calculator.c` contains the C source code. The `screenshots` folder
should contain genuine screenshots of the program running.

## How to Compile and Run

### Using GCC on Linux or macOS

Open a terminal in the project folder and run:

``` bash
gcc calculator.c -o calculator
./calculator
```

### Using GCC on Windows

Open Command Prompt or the VS Code terminal in the project folder and
run:

``` bash
gcc calculator.c -o calculator.exe
calculator.exe
```

If GCC is not recognised, install and configure a C compiler before
running these commands.

## Sample Run

``` text
--- MENU DRIVEN CALCULATOR ---
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Modulus (integers)
6. Exit
Enter your choice: 1
Enter two numbers: 12 8
Result = 20.00
```

## Testing

Test the program with:

  Operation / Test      Example input   Expected result
  --------------------- --------------- ------------------------
  Addition              12 and 8        20.00
  Subtraction           12 and 8        4.00
  Multiplication        12 and 8        96.00
  Division              12 and 4        3.00
  Division by zero      12 and 0        Error message
  Modulus               17 and 5        Remainder 2
  Invalid menu option   9               Invalid-choice message
  Exit                  6               Exit message

Run each test and confirm the actual output before marking the test as
passed.

## How It Works

1.  The program displays the operation menu.
2.  The user selects an option.
3.  For an arithmetic operation, the program reads two numbers.
4.  A `switch` statement performs the selected operation.
5.  The result or an appropriate error message is displayed.
6.  The menu is repeated until the user chooses Exit.

## Future Enhancements

-   Add scientific calculator operations.
-   Improve validation for non-numeric input.
-   Add a calculation history feature.
-   Create a graphical user interface.

## Submission Notes

-   Add the final, tested `calculator.c` source file.
-   Add screenshots captured from your own program execution.
-   Confirm the project title and team number with the course faculty.
-   Replace any sample output if the final program output differs.
-   Keep this README file in the root folder of the public GitHub
    repository.
