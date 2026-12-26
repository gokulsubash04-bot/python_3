# Python Assignment 3: While Loop, For Loop, and Function

This assignment covers while loops, control statements, for loops, and user-defined functions in Python.

## 1. While Loop and Control Statements

### Number Guessing Game

Create a game that generates a random number between 1 and 10. The user has three valid attempts to guess the number.

- Use `random.randint(1, 10)` to generate the secret number.
- Use a `while` loop to accept guesses.
- Use `continue` to skip out-of-range guesses.
- Use `break` when the user guesses correctly.
- Use `while ... else` to display a message when all attempts are exhausted.

**Sample Output:**

```text
Guess the number (between 1 and 10): 2
Too low. Try again.
Guess the number (between 1 and 10): 15
Your guess is out of range. Please guess a number between 1 and 10.
Guess the number (between 1 and 10): 5
Too high. Try again.
Guess the number (between 1 and 10): 3
Congratulations! You guessed the correct number.
```

## 2. For Loop

### Multiplication Table Generator

Generate the multiplication table of a given number from 1 to 10 using a `for` loop and `range(1, 11)`.

**Sample Output:**

```text
Enter the number for which you want the multiplication table: 5
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## 3. Function

### BMI Calculator

Calculate Body Mass Index (BMI) using a user-defined function called `calculate_bmi(weight, height)`.

**Formula:**

```text
BMI = weight (kg) / height (m)^2
```

The program accepts weight and height from the user and displays the calculated BMI to two decimal places.

**Sample Output:**

```text
Enter your weight in kg: 58
Enter your height in meters: 1.62
Your BMI is: 22.10
```

## Requirements

- Python 3
- No external libraries required.
