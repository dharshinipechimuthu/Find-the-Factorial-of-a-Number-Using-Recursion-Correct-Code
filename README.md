# Find-the-Factorial-of-a-Number-Using-Recursion-Correct-Code
def fact(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * fact(n - 1)

num = int(input("Enter an integer: "))
result = fact(num)
print("The factorial of", num, "is:", result)

Output:
Enter an integer: 5
The factorial of 5 is: 120
