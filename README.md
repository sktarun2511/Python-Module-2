# Student Name: TARUN K

**Registration Number:** 212226040562

## 1. Built-in Functions: Binary Conversion

### 🎯 Aim
To convert the integer `16` to its binary representation using Python's built-in `bin()` function.

### 🧠 Algorithm
1. Assign `16` to a variable.
2. Convert it with `bin()`.
3. Display the binary string.

### 💻 Program
```python
number = 16
binary_value = bin(number)
print(binary_value)
```

### Output
```text
0b10000
```

### Result
The program converts the integer 16 to its binary representation.

## 2. Functions in Python: Modulo Calculator

### 🎯 Aim
To define a function that calculates and prints the remainder of two integers using `%`.

### 🧠 Algorithm
1. Define `result(a, b)`.
2. Inside the function, calculate and print `a % b`.
3. Read two integers and pass them to the function.

### 💻 Program
```python
def result(a, b):
    print(a % b)

first_number = int(input())
second_number = int(input())
result(first_number, second_number)
```

### Output
```text
Input: 17
Input: 5
2
```

### Result
The function correctly calculates and displays the modulo of the two inputs.

## 3. Lambda Function: Addition of Two Numbers

### 🎯 Aim
To add two integers using a lambda function.

### 🧠 Algorithm
1. Read two integers.
2. Define a lambda function that returns their sum.
3. Call the lambda and print the returned sum.

### 💻 Program
```python
first_number = int(input())
second_number = int(input())
add = lambda a, b: a + b
print(add(first_number, second_number))
```

### Output
```text
Input: 12
Input: 8
20
```

### Result
The lambda function returns and displays the sum of the two integers.

## 4. Looping Patterns: Pascal's Triangle Generator

### 🎯 Aim
To generate the requested number of rows of Pascal's Triangle using loops.

### 🧠 Algorithm
1. Read the number of rows.
2. For each row, print leading spaces to shape the triangle.
3. Start the row's first value at 1.
4. Generate the next value from the current binomial coefficient and print the row.

### 💻 Program
```python
rows = int(input())

for row in range(rows):
    print(" " * (rows - row - 1), end="")
    value = 1
    for column in range(row + 1):
        print(value, end=" " if column < row else "")
        value = value * (row - column) // (column + 1)
    print()
```

### Output
```text
Input: 5
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

### Result
The program generates Pascal's Triangle for the specified number of rows.

## 5. Loops in Python: Palindrome Number Checker

### 🎯 Aim
To check whether a non-negative integer reads the same forward and backward by reversing its digits with a loop.

### 🧠 Algorithm
1. Read a non-negative integer and save a copy.
2. Initialize the reversed number to zero.
3. Repeatedly take the last digit, append it to the reversed number, and remove it from the copy.
4. Compare the reversed number with the original and print the result.

### 💻 Program
```python
number = int(input())
temporary = number
reversed_number = 0

while temporary > 0:
    digit = temporary % 10
    reversed_number = reversed_number * 10 + digit
    temporary //= 10

if reversed_number == number:
    print("Palindrome number")
else:
    print("Not a palindrome number")
```

### Output
```text
Input: 12321
Palindrome number
```

### Result
The loop-based program correctly checks whether the given non-negative integer is a palindrome.