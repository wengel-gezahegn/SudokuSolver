# Sudoku Solver

A Java application that automatically solves Sudoku puzzles using the **Backtracking Algorithm**.

## 📌 Overview

This project takes an unsolved Sudoku puzzle as input and fills in all the missing numbers while following the standard Sudoku rules.

The program uses the Backtracking algorithm to explore possible solutions until it finds the correct one.

## ✨ Features

- Solves any valid 9×9 Sudoku puzzle
- Uses the Backtracking algorithm
- Displays the original Sudoku board
- Displays the solved Sudoku board
- Simple and easy-to-understand Java implementation

## 🛠 Technologies Used

- Java
- IntelliJ IDEA
- Git
- GitHub

## 🧠 Algorithm

The solver uses the **Backtracking Algorithm**, which works by:

1. Finding an empty cell.
2. Trying numbers from 1 to 9.
3. Checking whether the number is valid in the current row, column, and 3×3 box.
4. Moving to the next empty cell if the number is valid.
5. Backtracking if no valid number can be placed.
6. Continuing until the puzzle is completely solved.

## ▶️ How to Run

1. Clone the repository.

```
git clone https://github.com/wengel-gezahegn/SudokuSolver.git
```

2. Open the project in IntelliJ IDEA.

3. Run `Main.java`.

## 📷 Sample Output

Original Sudoku:

5 3 0 0 7 0 0 0 0

6 0 0 1 9 5 0 0 0

...

Solved Sudoku:

5 3 4 6 7 8 9 1 2

6 7 2 1 9 5 3 4 8

1 9 8 3 4 2 5 6 7

8 5 9 7 6 1 4 2 3

4 2 6 8 5 3 7 9 1

7 1 3 9 2 4 8 5 6

9 6 1 5 3 7 2 8 4

2 8 7 4 1 9 6 3 5

3 4 5 2 8 6 1 7 9

## 🎯 Learning Outcomes

Through this project, I learned:

- Backtracking algorithms
- Recursion in Java
- Problem-solving techniques
- Matrix manipulation
- Git and GitHub project management

## 👩‍💻 Author

**Wengel Gezahegn**

Computer Science and Engineering Student

GitHub: https://github.com/wengel-gezahegn

---

This project was completed as part of the **Prodigy InfoTech Software Development Internship**.