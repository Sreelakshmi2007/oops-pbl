# Simple Calculator

## 1. Project Overview

**Simple Calculator** is a basic console-based calculator developed
using Java. It accepts two numbers and an arithmetic operator from the
user, performs the selected calculation, and displays the result.

The program uses Java's `Scanner` class to read input and a `switch`
statement to select the arithmetic operation.

## 2. Project Structure

``` text
SimpleCalculator/
├── simplecalculator/
│   └── simplecalculator.java
└── README.md
```

> **Note:** The source code is Java, not Python. Because it declares
> `package simplecalculator;`, save the file as `simplecalculator.java`
> inside the `simplecalculator` folder. The filename must match the
> public class name.

## 3. Objectives

-   Accept two numbers from the user.
-   Perform addition, subtraction, multiplication, and division.
-   Display the calculated result.
-   Handle division by zero.
-   Display a message when the operator is invalid.

## 4. Technologies Used

-   **Programming language:** Java
-   **Input handling:** `Scanner` class
-   **Decision-making:** `switch` statement
-   **Data type:** `double` for numbers and result

## 5. Features

1.  **Addition (+):** Adds the two entered numbers.
2.  **Subtraction (-):** Subtracts the second number from the first.
3.  \*\*Multiplication (\*):\*\* Multiplies the two numbers.
4.  **Division (/):** Divides the first number by the second number.
5.  **Error handling:** Prevents division by zero and reports invalid
    operators.

## 6. How the Program Works

1.  The program creates a `Scanner` object to accept keyboard input.
2.  It asks the user to enter the first number.
3.  It asks the user to enter an arithmetic operator.
4.  It asks the user to enter the second number.
5.  A `switch` statement checks the operator and performs the matching
    calculation.
6.  For division, the program checks whether the second number is zero.
7.  The result is displayed, and the scanner is closed.

## 7. How to Compile and Run

### Step 1: Create the project folder

Create a folder named `SimpleCalculator`.

### Step 2: Create the package folder

Inside `SimpleCalculator`, create another folder named
`simplecalculator`.

### Step 3: Save the Java file

Save the given source code as:

``` text
SimpleCalculator/simplecalculator/simplecalculator.java
```

### Step 4: Open a terminal

Open the terminal in the `SimpleCalculator` folder.

### Step 5: Compile the program

``` bash
javac simplecalculator/simplecalculator.java
```

### Step 6: Run the program

``` bash
java -cp . simplecalculator.simplecalculator
```

## 8. Sample Output

### Example 1: Addition

``` text
Enter first number: 10
Enter an operator (+, -, *, /): +
Enter second number: 20
Result = 30.0
```

### Example 2: Multiplication

``` text
Enter first number: 5
Enter an operator (+, -, *, /): *
Enter second number: 4
Result = 20.0
```

### Example 3: Division by Zero

``` text
Enter first number: 10
Enter an operator (+, -, *, /): /
Enter second number: 0
Error: Cannot divide by zero.
```

### Example 4: Invalid Operator

``` text
Enter first number: 10
Enter an operator (+, -, *, /): %
Enter second number: 2
Invalid operator.
```

## 9. Advantages

-   Simple and easy to use.
-   Performs four basic arithmetic operations.
-   Uses simple Java concepts.
-   Handles division by zero.
-   Accepts decimal numbers using the `double` data type.

## 10. Limitations

-   Performs only four basic arithmetic operations.
-   Accepts only two numbers per calculation.
-   Runs in the console and does not have a graphical user interface.
-   Does not repeatedly calculate multiple expressions in one execution.

## 11. Conclusion

The Simple Calculator project demonstrates the basic concepts of Java
programming, including user input, variables, data types, conditional
selection using a `switch` statement, arithmetic operations, and error
handling. It is a beginner-friendly project that helps understand how
Java can be used to develop simple real-world applications.
