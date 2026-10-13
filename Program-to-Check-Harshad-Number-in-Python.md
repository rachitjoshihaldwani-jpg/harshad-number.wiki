# INTRODUCTION

A [Harshad Number](https://www.tpointtech.com/program-to-check-harshad-number) is a number that is divisible by the sum of its digits. It is also known as a Niven number. For example, 18 is a Harshad number because the sum of its digits is 9, and 18 is divisible by 9.

In this article, we will learn how to write a Python program to check whether a given number is a Harshad number, understand the algorithm, and explore examples with their outputs.

**What Is a Harshad Number?**

A Harshad number is a positive integer that can be divided evenly by the sum of its digits.

For example, consider the number 156:

Sum of digits = 1 + 5 + 6 = 12

Divide the number by the sum of its digits: 156 ÷ 12 = 13

Since the remainder is zero, 156 is a Harshad number.

Similarly, 19 is not a Harshad number because the sum of its digits is 10, and 19 is not divisible by 10.

**Algorithm to Check a Harshad Number**

Follow these steps to determine whether a number is a Harshad number:

Start the program.

Input a positive integer.

Store the original number in a separate variable.

Extract each digit using the modulo operator (%).

Calculate the sum of all digits.

Check whether the original number is divisible by the sum of its digits.

If the remainder is zero, print that the number is a Harshad number. Otherwise, print that it is not.

Stop the program.

**Python Program to Check Harshad Number**

The following program accepts a number from the user and checks whether it is a Harshad number.

num = int(input("Enter a number: "))

if num <= 0:
    print("Please enter a positive integer.")
else:
    original = num
    digit_sum = 0

    while num > 0:
        digit = num % 10
        digit_sum += digit
        num //= 10

    if original % digit_sum == 0:
        print(original, "is a Harshad number.")
    else:
        print(original, "is not a Harshad number.")

Output

Enter a number: 156
156 is a Harshad number.

Explanation

num = int(input(...)) accepts an integer from the user.

original = num preserves the original number for the divisibility check.

num % 10 extracts the last digit.

digit_sum += digit adds the extracted digit to the total.

num //= 10 removes the last digit.

original % digit_sum == 0 checks whether the original number is divisible by the sum of its digits.

If the remainder is zero, the number is a Harshad number.

**Example 2: Check a Number That Is Not a Harshad Number**

Consider the number 19.

num = 19
digit_sum = 1 + 9

if num % digit_sum == 0:
    print("Harshad number")
else:
    print("Not a Harshad number")

Output:

Not a Harshad number

The sum of the digits is 10. Since 19 divided by 10 leaves a remainder, 19 is not a Harshad number.

Example 3: Check Whether 1729 Is a Harshad Number

The number 1729 is another example of a Harshad number.

num = 1729
digit_sum = sum(int(digit) for digit in str(num))

if num % digit_sum == 0:
    print(num, "is a Harshad number.")
else:
    print(num, "is not a Harshad number.")

Output:

1729 is a Harshad number.

The sum of the digits is 1 + 7 + 2 + 9 = 19. Since 1729 ÷ 19 = 91, the number is divisible by the sum of its digits.

Harshad Numbers Between 1 and 100

Some Harshad numbers between 1 and 100 are:

1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 18, 20, 21, 24, 27, 30, 36, 40, 42, 45, 48, 50, 54, 60, 63, 70, 72, 80, 81, 84, 90, 100.

Every positive single-digit integer is a Harshad number because each digit is divisible by itself.

Time and Space Complexity

Time complexity: O(d), where d is the number of digits in the input number.

Space complexity: O(1) auxiliary space for the iterative approach.

The program processes each digit once, making it efficient for checking ordinary integer inputs.

**Conclusion**

A Python program to check a Harshad number demonstrates how loops, arithmetic operators, and conditional statements can be used to solve a number-based programming problem. By calculating the sum of the digits and checking divisibility, we can determine whether a positive integer is a Harshad number.

For more Python programming examples and tutorials, visit TPointTech.