# Priyanshiassigment.py
#area of the rectangle.
x=4
y=5
area=x*y
print(area)
# average  calculate of the three number.
a=3
b=4
c=6
sum=a+b+c
avg=sum/3
print(avg)
#square and cube of a number.
print(a*a)
print(a*a*a)
#Convert temperature from Celsius to 
#celsius= float(input(enter the temperture))
#fahren=(celsius*9/5)+32
#print(fahren)
#Swap two numbers without third 
p=3
q=4
p,q=q,p
print("the value of a",p)
print("the value of b",q)
//assigment 2
Q1--
sum = 0:
for i in range(1, 11):
sum += i
print("Sum =", sum)
n = int(input("Enter a number: "))
//Q2--
fact = 1
for i in range(1, n + 1):
fact *= i
print("Factorial =", fact)
//Q3--
n = int(input("How many terms? "))
a, b = 0, 1
for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
//Q4--
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print("Largest =", a)
elif b >= a and b >= c:
    print("Largest =", b)
else:
    print("Largest =", c)
Q5----	
name = input("Enter Student Name: ")
roll = input("Enter Roll No: ")

total = 0
for i in range(1, 6):
    marks = float(input(f"Enter marks of Subject {i}: "))
    total += marks

percentage = total / 5

if percentage >= 90:
    grade = "A+"
elif percentage >= 80:
    grade = "A"
elif percentage >= 70:
    grade = "B"
elif percentage >= 60:
    grade = "C"
elif percentage >= 40:
    grade = "D"
else:
    grade = "Fail"

print("\n----- RESULT -----")
print("Name:", name)
print("Roll No:", roll)
print("Percentage:", percentage)
print("Grade:", grade)
//assigment 3
Q1
def print_numbers():
 for i in range(1, 11):
 print(i)
print_numbers()
Q2
def sum_n(n):
total = 0
for i in range(1, n + 1):
 total += i
return total
n = int(input("Enter N: "))
print("Sum =", sum_n(n))
Q3
def reverse_num(n):
    rev = 0
    while n > 0:
        digit = n % 10
        rev = rev * 10 + digit
        n = n // 10
    return rev
num = int(input("Enter a number: "))
print("Reverse =", reverse_num(num))
 Q4
 def count_digits(n):
    count = 0
    while n > 0:
        count += 1
        n = n // 10
    return count
num = int(input("Enter a number: "))
print("Number of digits =", count_digits(num))
Q5
def palindrome(n):
    temp = n
    rev = 0
    while n > 0:
        digit = n % 10
        rev = rev * 10 + digit
        n = n // 10
    if temp == rev:
        return "Palindrome"
    else:
        return "Not Palindrome"
num = int(input("Enter a number: "))
print(palindrome(num))
Q6
def fibonacci(n):
    a, b = 0, 1

    for i in range(n):
        print(a, end=" ")
        a, b = b, a + b

n = int(input("Enter number of terms: "))
fibonacci(n)
Q7
def add(a, b):
    return a + b
def subtract(a, b):
    return a - b
def multiply(a, b):
    return a * b
def divide(a, b):
    if b != 0:
        return a / b
    return "Cannot divide by zero"
print("1. Add")
print("2. Subtract")
print("3. Multiply")
print("4. Divide")
choice = int(input("Enter choice (1-4): "))
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))
if choice == 1:
    print("Result =", add(a, b))
elif choice == 2:
    print("Result =", subtract(a, b))
elif choice == 3:
    print("Result =", multiply(a, b))
elif choice == 4:
    print("Result =", divide(a, b))
else:
    print("Invalid Choice")


