PYTHON FAST GUIDE - COMPLETE LEARNING ROADMAP
PART 1: BASICS
1. VARIABLES
What is it?
Variables are containers that store data values. They hold information that you want touse in your program.
Why is it used?
To store and manage data that changes or needs to be reused multiple times.
Key Points
Variable name cannot start with a number
Variable names are case-sensitive (name ≠ Name)
No need to declare data type explicitly
Use meaningful names for variables
Example
Important Notes
Don't use Python keywords as variable names
Use snake_case for naming (my_variable, not myVariable)
2. DATA TYPES
What is it?
Data types specify the kind of value a variable holds. Python has different data typesfor different purposes.
Why is it used?
Different operations require different data types. Understanding data types helpsyou manipulate data correctly.
Key Points
String: Text data ("hello")
Integer: Whole numbers (42, -5)
python
name
=
"Raj"
age
=
25
price
=
99.99
is_active
=
True
Float: Decimal numbers (3.14, -0.5)
Boolean: True or False
List: Ordered collection, can be modified
Tuple: Ordered collection, cannot be modified
Dictionary: Key-value pairs
Set: Unordered, unique items only
Example
Important Notes
Use type(variable) to check data type
Be careful with implicit type conversion
3. OPERATORS
What is it?
Operators perform operations on variables and values. They allow you to docalculations, comparisons, and logic operations.
Why is it used?
To manipulate data, compare values, and make logical decisions in your program.
Key Points
Arithmetic Operators:
(Addition), - (Subtraction), * (Multiplication), / (Division)
% (Modulus - remainder), ** (Exponent), // (Floor Division)
Comparison Operators:
== (Equal), != (Not equal), > (Greater), < (Less)
= (Greater or equal), <= (Less or equal)
Logical Operators:
python
text
=
"Hello"
# String
count
=
10
# Integer
price
=
19.99
# Float
is_valid
=
True
# Boolean
items
=
[
1
,
2
,
3
]
# List
colors
=
(
"red"
,
"blue"
)
# Tuple
person
=
{
"name"
:
"Raj"
}
# Dictionary
unique
=
{
1
,
2
,
3
}
# Set
and (Both must be True), or (At least one True), not (Reverses value)
Assignment Operators:
= (Assign), += (Add and assign), -= (Subtract and assign)
*= (Multiply and assign), /= (Divide and assign)
Example
Important Notes
Operator precedence: ** > *, /, % > +, -
Use parentheses for clarity
4. KEYWORDS
What is it?
Keywords are reserved words with special meaning in Python. You cannot use them asvariable names.
Why is it used?
They define the structure and flow of your program (control, functions, classes,etc.).
Key Points
Control flow: if, else, elif, for, while, break, continue
Function/Class: def, class, return, pass
python
# Arithmetic
result
=
10
+
5
# 15
remainder
=
10
%
3
# 1
power
=
2
**
3
# 8
# Comparison
is_equal
=
(
5
==
5
)
# True
is_greater
=
(
10
>
5
)
# True
# Logical
both_true
=
(
True
and
True
)
# True
either_true
=
(
True
or
False
)
# True
negated
=
not
True
# False
# Assignment
x
=
10
x
+=
5
# x is now 15
Exception: try, except, finally, raise
Other: import, from, as, True, False, None, and, or, not
Reserved for future: async, await
Example
Important Notes
Keywords are case-sensitive and must be lowercase
You'll memorize them naturally through use
5. INPUT AND OUTPUT
What is it?
Input takes data from the user, and output displays data to the user.
Why is it used?
To interact with users and show program results.
Key Points
print() displays output
input() takes user input (returns string)
Multiple values can be printed with commas
f-strings allow formatting: f"Hello {name}"
Example
python
# Using keywords
if
x
>
5
:
print
(
"Greater than 5"
)
elif
x
==
5
:
print
(
"Equal to 5"
)
else
:
print
(
"Less than 5"
)
def
my_function
(
)
:
return
"result"
try
:
result
=
10
/
0
except
:
print
(
"Error occurred"
)
python
Important Notes
input() always returns a string, convert if needed
Use f-strings or .format() for cleaner formatting
6. CONDITIONAL STATEMENTS
What is it?
Conditional statements execute different code based on whether a condition is true orfalse.
Why is it used?
To make decisions in your program and execute code selectively.
Key Points
if: Runs code if condition is True
else: Runs code if if-condition is False
elif: Checks multiple conditions
Conditions can use comparison and logical operators
Indentation matters (4 spaces or 1 tab)
Example
# Output
print
(
"Hello World"
)
print
(
"Name:"
,
"Raj"
,
"Age:"
,
25
)
print
(
f"I am
{
name
}
and I am
{
age
}
years old"
)
# Input
name
=
input
(
"Enter your name: "
)
age
=
int
(
input
(
"Enter your age: "
)
)
python
Important Notes
Python uses indentation to define code blocks
Use Ctrl+I to indent in most editors
7. LOOPS
What is it?
Loops repeat a block of code multiple times without writing it again.
Why is it used?
To automate repetitive tasks and work with collections of data.
Key Points
For Loop:
Iterates through a sequence (list, string, range)
Knows how many times it will run
Use range(start, stop, step) for numbers
While Loop:
Continues while a condition is True
Might run infinite times if not careful
Update condition inside the loop
Loop Control:
break: Exits the loop immediately
continue: Skips current iteration, goes to next
age
=
20
if
age
<
13
:
print
(
"Child"
)
elif
age
<
18
:
print
(
"Teenager"
)
elif
age
<
60
:
print
(
"Adult"
)
else
:
print
(
"Senior"
)
# Nested conditions
if
age
>=
18
:
if
age
<
60
:
print
(
"Working age"
)
Example
Important Notes
Avoid infinite loops (while without proper update)
range() is efficient for large sequences
PART 2: FUNCTIONS
8. FUNCTIONS
What is it?
Functions are reusable blocks of code that perform a specific task. Define once, usemultiple times.
Why is it used?
To avoid code repetition, organize code, and make it maintainable.
Key Points
Define with def keyword
Can have parameters (inputs) and return values (outputs)
Parameters can have default values
Functions should do one thing well
Use clear, descriptive names
python
# For loop
for
i
in
range
(
5
)
:
print
(
i
)
# 0, 1, 2, 3, 4
for
fruit
in
[
"apple"
,
"banana"
,
"cherry"
]
:
print
(
fruit
)
# While loop
count
=
0
while
count
<
5
:
print
(
count
)
count
+=
1
# Loop control
for
i
in
range
(
10
)
:
if
i
==
5
:
break
# Exits loop
if
i
==
2
:
continue
# Skips this iteration
print
(
i
)
Example
Important Notes
Return without value returns None
Use return to send value back to caller
Don't confuse parameters (in definition) with arguments (in call)
9. *ARGS AND **KWARGS
What is it?
Special syntax to accept variable number of arguments in functions.
*args: Accepts any number of positional arguments (tuple)
**kwargs: Accepts any number of keyword arguments (dictionary)
Why is it used?
When you don't know in advance how many arguments a function will receive.
Key Points
python
# Simple function
def
greet
(
)
:
print
(
"Hello!"
)
greet
(
)
# Function with parameters
def
add
(
a
,
b
)
:
return
a
+
b
result
=
add
(
5
,
3
)
# 8
# Function with default parameter
def
greet_person
(
name
=
"Friend"
)
:
print
(
f"Hello,
{
name
}
!"
)
greet_person
(
)
# Hello, Friend!
greet_person
(
"Raj"
)
# Hello, Raj!
# Function with multiple returns
def
get_name_age
(
)
:
return
"Raj"
,
25
name
,
age
=
get_name_age
(
)
*args collects arguments into a tuple
**kwargs collects keyword arguments into a dictionary
Can use them together: (regular_args, *args, **kwargs)
Names 'args' and 'kwargs' are just convention
Example
Important Notes
*args must come before **kwargs in definition
Unpacking: func(*list) or func(**dict)
10. LAMBDA FUNCTIONS
What is it?
Lambda is a small, unnamed function written in one line using lambda keyword.
Why is it used?
For simple, one-time-use functions. Often used with map(), filter(), and sort().
Key Points
python
# *args
def
sum_all
(
*
args
)
:
total
=
0
for
num
in
args
:
total
+=
num
return
total
print
(
sum_all
(
1
,
2
,
3
,
4
)
)
# 10
# **kwargs
def
print_info
(
**
kwargs
)
:
for
key
,
value
in
kwargs
.
items
(
)
:
print
(
f"
{
key
}
:
{
value
}
"
)
print_info
(
name
=
"Raj"
,
age
=
25
,
city
=
"Delhi"
)
# Output: name: Raj, age: 25, city: Delhi
# Together
def
my_func
(
a
,
*
args
,
**
kwargs
)
:
print
(
a
,
args
,
kwargs
)
my_func
(
1
,
2
,
3
,
name
=
"Raj"
,
age
=
25
)
# 1 (2, 3) {'name': 'Raj', 'age': 25}
Single expression only (no multiple statements)
Returns result of expression automatically
Can take any number of arguments
Written as: lambda arguments: expression
Example
Important Notes
Lambda is not faster, just shorter
Use def for complex functions, lambda for simple ones
11. MAP, FILTER, REDUCE
What is it?
Functions that apply operations to all items in a collection.
map(): Apply function to each item
filter(): Keep only items that meet condition
reduce(): Combine all items into single value
Why is it used?
For efficient processing of large collections without writing loops.
python
# Simple lambda
square
=
lambda
x
:
x
**
2
print
(
square
(
5
)
)
# 25
# Lambda with multiple arguments
add
=
lambda
x
,
y
:
x
+
y
print
(
add
(
3
,
5
)
)
# 8
# Using with map()
numbers
=
[
1
,
2
,
3
,
4
,
5
]
squared
=
list
(
map
(
lambda
x
:
x
**
2
,
numbers
)
)
print
(
squared
)
# [1, 4, 9, 16, 25]
# Using with filter()
even_numbers
=
list
(
filter
(
lambda
x
:
x
%
2
==
0
,
numbers
)
)
print
(
even_numbers
)
# [2, 4]
# Using with sorted()
students
=
[
(
"Raj"
,
25
)
,
(
"Ali"
,
23
)
,
(
"Sara"
,
24
)
]
sorted_by_age
=
sorted
(
students
,
key
=
lambda
x
:
x
[
1
]
)
Key Points
map() returns iterator, convert to list for display
filter() returns iterator
reduce() is in functools module
All work well with lambda functions
Example
Important Notes
List comprehension is often more readable than map/filter
[x
2 for x in numbers] instead of list(map(lambda x: x
2, numbers))
12. GLOBAL AND LOCAL VARIABLES
What is it?
Variables have scope - where they can be accessed.
Local: Inside function, only accessible inside
Global: Outside function, accessible everywhere
Why is it used?
To organize code and prevent unintended changes to variables.
Key Points
python
# MAP - Apply function to each item
numbers
=
[
1
,
2
,
3
,
4
,
5
]
doubled
=
list
(
map
(
lambda
x
:
x
*
2
,
numbers
)
)
print
(
doubled
)
# [2, 4, 6, 8, 10]
# FILTER - Keep items that pass test
even
=
list
(
filter
(
lambda
x
:
x
%
2
==
0
,
numbers
)
)
print
(
even
)
# [2, 4]
# REDUCE - Combine all to single value
from
functools
import
reduce
total
=
reduce
(
lambda
x
,
y
:
x
+
y
,
numbers
)
print
(
total
)
# 15
# Real example
prices
=
[
100
,
200
,
300
]
with_tax
=
list
(
map
(
lambda
x
:
x
*
1.18
,
prices
)
)
expensive
=
list
(
filter
(
lambda
x
:
x
>
200
,
with_tax
)
)
Local variables shadow global variables with same name
Use global keyword to modify global variable inside function
Functions can read global variables but not modify without keyword
Global variables are in module scope, local in function scope
Example
Important Notes
Avoid global variables when possible
Use function parameters instead for cleaner code
python
x
=
10
# Global variable
def
my_function
(
)
:
y
=
5
# Local variable
print
(
x
)
# Can read global: 10
print
(
y
)
# Can read local: 5
print
(
x
)
# 10
# print(y) # Error - y not defined outside function
# Modifying global
count
=
0
def
increment
(
)
:
global
count
count
+=
1
increment
(
)
print
(
count
)
# 1
# Shadowing
name
=
"Global"
def
test
(
)
:
name
=
"Local"
# Creates new local variable
print
(
name
)
# Local
test
(
)
print
(
name
)
# Global
13. RECURSION
What is it?
A function calling itself. It breaks big problem into smaller similar problems.
Why is it used?
For problems that have repetitive structure (like tree traversal, factorial, etc.).
Key Points
Must have base case (when to stop)
Must progress toward base case
Each call uses memory (stack)
Can be slow for large inputs
Sometimes slower than loops, but more elegant
Example
Important Notes
Without base case, function runs forever (stack overflow)
Iteration is usually faster than recursion
python
# Factorial
def
factorial
(
n
)
:
if
n
<=
1
:
# Base case
return
1
else
:
return
n
*
factorial
(
n
-
1
)
# Recursive call
print
(
factorial
(
5
)
)
# 120
# Sum of list
def
sum_list
(
lst
)
:
if
len
(
lst
)
==
0
:
# Base case
return
0
else
:
return
lst
[
0
]
+
sum_list
(
lst
[
1
:
]
)
# Recursive call
print
(
sum_list
(
[
1
,
2
,
3
,
4
]
)
)
# 10
# Fibonacci
def
fibonacci
(
n
)
:
if
n
<=
1
:
return
n
return
fibonacci
(
n
-
1
)
+
fibonacci
(
n
-
2
)
14. DECORATORS
What is it?
A function that modifies another function or class without changing its source code.
Why is it used?
To add functionality to existing functions (logging, timing, authentication, etc.).
Key Points
Takes function as input, returns modified function
Wraps original function with additional code
Applied using @decorator_name syntax
Common in web frameworks (Flask, Django)
Example
python
Important Notes
@decorator is shorthand for: func = decorator(func)
Decorators preserve function behavior, just add features
PART 3: DATA STRUCTURES
15. STRINGS
What is it?
Strings are sequences of characters (text). Immutable (cannot be changed aftercreation).
Why is it used?
To store and manipulate text data.
# Simple decorator
def
my_decorator
(
func
)
:
def
wrapper
(
)
:
print
(
"Before function"
)
func
(
)
print
(
"After function"
)
return
wrapper
@my_decorator
def
say_hello
(
)
:
print
(
"Hello!"
)
say_hello
(
)
# Output:
# Before function
# Hello!
# After function
# Decorator with arguments
def
my_decorator
(
func
)
:
def
wrapper
(
*
args
,
**
kwargs
)
:
print
(
f"Calling
{
func
.
__name__
}
"
)
return
func
(
*
args
,
**
kwargs
)
return
wrapper
@my_decorator
def
add
(
a
,
b
)
:
return
a
+
b
result
=
add
(
5
,
3
)
# Prints: Calling add
Key Points
Created with quotes: "hello", 'hello', """hello"""
Index from 0: "hello"[0] = "h"
Negative index: "hello"[-1] = "o"
Slicing: "hello"[1:4] = "ell"
Immutable: once created, cannot change individual characters
Many useful methods: upper(), lower(), replace(), split(), join(), etc.
Example
Important Notes
Strings are immutable; assignment creates new string
String methods return new string, don't modify original
16. LISTS
What is it?
Lists are ordered collections that can be modified. Can contain different data types.
Why is it used?
To store multiple related items that need to be managed together.
Key Points
python
text
=
"Hello World"
# Accessing
print
(
text
[
0
]
)
# H
print
(
text
[
-
1
]
)
# d
print
(
text
[
0
:
5
]
)
# Hello
# Common methods
print
(
text
.
upper
(
)
)
# HELLO WORLD
print
(
text
.
lower
(
)
)
# hello world
print
(
text
.
replace
(
"World"
,
"Python"
)
)
# Hello Python
print
(
text
.
split
(
)
)
# ['Hello', 'World']
print
(
"-"
.
join
(
[
'a'
,
'b'
,
'c'
]
)
)
# a-b-c
print
(
text
.
startswith
(
"Hello"
)
)
# True
print
(
"o"
in
text
)
# True
# Formatting
name
=
"Raj"
age
=
25
print
(
f"My name is
{
name
}
and I am
{
age
}
"
)
Created with brackets: [1, 2, 3]
Mutable: can add, remove, modify items
Can contain mixed types: [1, "hello", 3.14]
Index from 0, negative indexing supported
Slicing works like strings
Many methods: append(), insert(), remove(), pop(), sort(), etc.
Example
Important Notes
Lists are mutable, strings are immutable
Be careful with list references (they point to same object)
17. TUPLES
What is it?
Tuples are ordered collections similar to lists, but immutable (cannot be changed).
python
fruits
=
[
"apple"
,
"banana"
,
"cherry"
]
# Accessing
print
(
fruits
[
0
]
)
# apple
print
(
fruits
[
-
1
]
)
# cherry
# Modifying
fruits
[
1
]
=
"mango"
# ["apple", "mango", "cherry"]
fruits
.
append
(
"date"
)
# Add at end
fruits
.
insert
(
1
,
"berry"
)
# Insert at index 1
fruits
.
remove
(
"banana"
)
# Remove by value
fruits
.
pop
(
)
# Remove last item
fruits
.
pop
(
0
)
# Remove by index
# Useful methods
fruits
.
sort
(
)
# Sort alphabetically
fruits
.
reverse
(
)
# Reverse order
print
(
len
(
fruits
)
)
# Length
print
(
"apple"
in
fruits
)
# Check if exists
# Slicing
numbers
=
[
0
,
1
,
2
,
3
,
4
,
5
]
print
(
numbers
[
1
:
4
]
)
# [1, 2, 3]
print
(
numbers
[
:
:
2
]
)
# [0, 2, 4] - every 2nd item
Why is it used?
When you need fixed data that shouldn't be modified, or as dictionary keys.
Key Points
Created with parentheses: (1, 2, 3)
Immutable: cannot add, remove, or modify
Slightly faster and use less memory than lists
Can be used as dictionary keys
Unpacking: a, b, c = (1, 2, 3)
Single item tuple needs comma: (1,)
Example
Important Notes
Tuples are immutable - safer for fixed data
Slightly faster than lists for iteration
python
coordinates
=
(
10
,
20
,
30
)
# Accessing
print
(
coordinates
[
0
]
)
# 10
print
(
coordinates
[
-
1
]
)
# 30
# Unpacking
x
,
y
,
z
=
coordinates
print
(
x
,
y
,
z
)
# 10 20 30
# Slicing
print
(
coordinates
[
1
:
]
)
# (20, 30)
# Methods
print
(
len
(
coordinates
)
)
# 3
print
(
coordinates
.
count
(
20
)
)
# 1
print
(
coordinates
.
index
(
20
)
)
# 1
# Using as dictionary key
location
=
{
(
0
,
0
)
:
"origin"
,
(
1
,
1
)
:
"point1"
}
# Cannot modify
# coordinates[0] = 5 # Error!
18. DICTIONARIES
What is it?
Dictionaries store key-value pairs. Access values using keys instead of indices.
Why is it used?
To store related data together with meaningful labels (keys).
Key Points
Created with curly braces: {"key": "value"}
Keys must be unique and immutable
Access with key: dict["key"]
Mutable: can add, remove, modify items
Keys are usually strings, can be numbers or tuples
Iteration gets keys by default
Useful methods: keys(), values(), items(), get(), pop(), update()
Example
python
Important Notes
Use .get() instead of [] to avoid KeyError
Dictionaries are ordered since Python 3.7
19. SETS
What is it?
Sets are unordered collections containing only unique items. Duplicates areautomatically removed.
person
=
{
"name"
:
"Raj"
,
"age"
:
25
,
"city"
:
"Delhi"
}
# Accessing
print
(
person
[
"name"
]
)
# Raj
print
(
person
.
get
(
"age"
)
)
# 25
print
(
person
.
get
(
"email"
,
"N/A"
)
)
# N/A (default value)
# Modifying
person
[
"age"
]
=
26
# Update existing
person
[
"email"
]
=
"raj@email.com"
# Add new
# Methods
print
(
person
.
keys
(
)
)
# dict_keys(['name', 'age', 'city', 'email'])
print
(
person
.
values
(
)
)
# dict_values(['Raj', 26, 'Delhi', 'raj@email.com'])
for
key
,
value
in
person
.
items
(
)
:
print
(
f"
{
key
}
:
{
value
}
"
)
# Removing
del
person
[
"email"
]
# Remove by key
person
.
pop
(
"city"
)
# Remove and return value
# Merging
person
.
update
(
{
"country"
:
"India"
,
"age"
:
27
}
)
# Nested dictionaries
student
=
{
"name"
:
"Raj"
,
"courses"
:
{
"python"
:
95
,
"java"
:
87
}
}
print
(
student
[
"courses"
]
[
"python"
]
)
# 95
Why is it used?
When you need unique items and don't care about order. Great for membershiptesting.
Key Points
Created with curly braces: {1, 2, 3}
Only unique items (duplicates removed)
No indexing (unordered)
Mutable: can add and remove
No duplicate keys like dictionaries
Useful for membership testing (in operator)
Set operations: union, intersection, difference
Example
Important Notes
Use sets for fast membership testing
Cannot access items by index
Useful for removing duplicates
python
numbers
=
{
1
,
2
,
2
,
3
,
3
,
3
,
4
}
print
(
numbers
)
# {1, 2, 3, 4} - duplicates removed
# Adding and removing
numbers
.
add
(
5
)
# {1, 2, 3, 4, 5}
numbers
.
remove
(
3
)
# {1, 2, 4, 5} - Error if not found
numbers
.
discard
(
10
)
# No error if not found
numbers
.
pop
(
)
# Remove random item
# Set operations
set1
=
{
1
,
2
,
3
}
set2
=
{
3
,
4
,
5
}
print
(
set1
.
union
(
set2
)
)
# {1, 2, 3, 4, 5}
print
(
set1
.
intersection
(
set2
)
)
# {3}
print
(
set1
.
difference
(
set2
)
)
# {1, 2}
# Membership testing
print
(
2
in
set1
)
# True
# Using set to remove duplicates
items
=
[
1
,
2
,
2
,
3
,
3
,
3
,
4
]
unique_items
=
list
(
set
(
items
)
)
20. LIST COMPREHENSION
What is it?
Concise way to create a new list by applying an operation to each item in an existingsequence.
Why is it used?
More readable and efficient than for loops for simple transformations.
Key Points
Syntax: [expression for item in sequence]
Can include condition: [expression for item in sequence if condition]
Works with any iterable (list, string, range, etc.)
Returns new list, doesn't modify original
More efficient than map() with lambda
Example
python
# Basic comprehension
numbers
=
[
1
,
2
,
3
,
4
,
5
]
squared
=
[
x
**
2
for
x
in
numbers
]
print
(
squared
)
# [1, 4, 9, 16, 25]
# With condition
even_squared
=
[
x
**
2
for
x
in
numbers
if
x
%
2
==
0
]
print
(
even_squared
)
# [4, 16]
# String list comprehension
words
=
[
"hello"
,
"world"
,
"python"
]
lengths
=
[
len
(
word
)
for
word
in
words
]
print
(
lengths
)
# [5, 5, 6]
# Nested comprehension
matrix
=
[
[
1
,
2
,
3
]
,
[
4
,
5
,
6
]
]
flattened
=
[
x
for
row
in
matrix
for
x
in
row
]
print
(
flattened
)
# [1, 2, 3, 4, 5, 6]
# With multiple conditions
result
=
[
x
for
x
in
range
(
20
)
if
x
%
2
==
0
if
x
%
3
==
0
]
print
(
result
)
# [0, 6, 12, 18]
# Dictionary comprehension
squares_dict
=
{
x
:
x
**
2
for
x
in
range
(
1
,
6
)
}
print
(
squares_dict
)
# {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
Important Notes
More Pythonic and readable than map/filter
Can be harder to read if too complex
21. COLLECTIONS MODULE
What is it?
Module providing specialized data structures beyond lists, tuples, dicts, and sets.
Why is it used?
For specific use cases: counting items, ordered dictionaries, double-endedqueues, etc.
Key Points
Counter: Count occurrences of items
defaultdict: Dictionary with default values
OrderedDict: Dictionary maintaining insertion order (Python 3.7+ regular dicts do this)
deque: Double-ended queue (efficient append/pop from both ends)
namedtuple: Tuple with named fields
Example
python
Important Notes
Counter is useful for statistics
deque is more efficient than list for queue operations
PART 4: OBJECT-ORIENTED PROGRAMMING
22. CLASSES AND OBJECTS
What is it?
Classes are blueprints for creating objects. Objects are instances of classes containingdata (attributes) and behavior (methods).
Why is it used?
To organize code into logical units and model real-world entities.
Key Points
Class is template, object is instance
Attributes: data/variables inside class
Methods: functions inside class
from
collections
import
Counter
,
deque
,
defaultdict
# Counter - count occurrences
items
=
[
'apple'
,
'banana'
,
'apple'
,
'cherry'
,
'banana'
,
'apple'
]
count
=
Counter
(
items
)
print
(
count
)
# Counter({'apple': 3, 'banana': 2, 'cherry': 1})
print
(
count
.
most_common
(
2
)
)
# [('apple', 3), ('banana', 2)]
# deque - double-ended queue
q
=
deque
(
[
1
,
2
,
3
]
)
q
.
append
(
4
)
# Add to right
q
.
appendleft
(
0
)
# Add to left
q
.
pop
(
)
# Remove from right
q
.
popleft
(
)
# Remove from left
# defaultdict - returns default value if key missing
from
collections
import
defaultdict
d
=
defaultdict
(
int
)
d
[
'count'
]
+=
1
# No KeyError, starts at 0
print
(
d
)
# defaultdict(<class 'int'>, {'count': 1})
# defaultdict with list
d
=
defaultdict
(
list
)
d
[
'fruits'
]
.
append
(
'apple'
)
d
[
'fruits'
]
.
append
(
'banana'
)
self parameter refers to the object itself
init
is constructor (runs when object created)
Use self to access attributes and methods
Example
Important Notes
Don't forget self parameter in methods
init
is special method called automatically
Each object has its own attributes
23. INHERITANCE
What is it?
Inheritance allows a new class (child) to take properties and methods from an existingclass (parent).
python
class
Car
:
def
__init__
(
self
,
brand
,
color
)
:
self
.
brand
=
brand
self
.
color
=
color
self
.
speed
=
0
def
accelerate
(
self
)
:
self
.
speed
+=
10
def
brake
(
self
)
:
self
.
speed
=
0
def
info
(
self
)
:
return
f"A
{
self
.
color
}
{
self
.
brand
}
going
{
self
.
speed
}
km/h"
# Creating objects
car1
=
Car
(
"Toyota"
,
"red"
)
car2
=
Car
(
"Honda"
,
"blue"
)
# Using methods
car1
.
accelerate
(
)
car1
.
accelerate
(
)
print
(
car1
.
info
(
)
)
# A red Toyota going 20 km/h
# Accessing attributes
print
(
car2
.
brand
)
# Honda
Why is it used?
To reuse code and create logical hierarchies.
Key Points
Child class inherits from parent class
Use super() to call parent methods
Can override parent methods in child
Child can add new methods/attributes
Multiple inheritance allowed but use carefully
Example
python
Important Notes
Always call super().
init
() in child constructor
Child class can override parent methods
Use isinstance(obj, Class) to check type
24. POLYMORPHISM
What is it?
Polymorphism means "many forms". It allows objects of different classes to be used
class
Animal
:
def
__init__
(
self
,
name
)
:
self
.
name
=
name
def
speak
(
self
)
:
print
(
f"
{
self
.
name
}
makes a sound"
)
class
Dog
(
Animal
)
:
def
speak
(
self
)
:
print
(
f"
{
self
.
name
}
barks"
)
def
fetch
(
self
)
:
print
(
f"
{
self
.
name
}
fetches the ball"
)
class
Cat
(
Animal
)
:
def
speak
(
self
)
:
print
(
f"
{
self
.
name
}
meows"
)
# Using inheritance
dog
=
Dog
(
"Buddy"
)
dog
.
speak
(
)
# Buddy barks
dog
.
fetch
(
)
# Buddy fetches the ball
cat
=
Cat
(
"Whiskers"
)
cat
.
speak
(
)
# Whiskers meows
# Using super()
class
Dog2
(
Animal
)
:
def
speak
(
self
)
:
super
(
)
.
speak
(
)
# Calls parent method
print
(
f"
{
self
.
name
}
wags tail"
)
dog2
=
Dog2
(
"Max"
)
dog2
.
speak
(
)
interchangeably.
Why is it used?
To write flexible code that works with different object types.
Key Points
Same method name, different behavior in different classes
Based on object type, correct method is called
Makes code more flexible and reusable
Method overriding in child class is polymorphism
Example
Important Notes
Different classes, same method name = polymorphism
Don't need to know exact type to call method
python
class
Dog
:
def
speak
(
self
)
:
return
"Woof!"
class
Cat
:
def
speak
(
self
)
:
return
"Meow!"
class
Cow
:
def
speak
(
self
)
:
return
"Moo!"
def
animal_sound
(
animal
)
:
print
(
animal
.
speak
(
)
)
# Polymorphism - same function, different behavior
animals
=
[
Dog
(
)
,
Cat
(
)
,
Cow
(
)
]
for
animal
in
animals
:
animal_sound
(
animal
)
# Woof!, Meow!, Moo!
# All objects respond to speak() but differently
for
animal
in
animals
:
print
(
animal
.
speak
(
)
)
25. ENCAPSULATION
What is it?
Encapsulation hides internal details and protects data from unwanted changes.
Why is it used?
To create secure interfaces and prevent misuse of objects.
Key Points
Private attributes/methods: prefix with _ or __
Single underscore (_): convention, not strict
Double underscore (__): name mangling, harder to access
Public: no underscore, freely accessible
Use properties and methods to control access
Example
python
Important Notes
class
BankAccount
:
def
__init__
(
self
,
balance
)
:
self
.
__balance
=
balance
# Private
def
get_balance
(
self
)
:
return
self
.
__balance
def
deposit
(
self
,
amount
)
:
if
amount
>
0
:
self
.
__balance
+=
amount
def
withdraw
(
self
,
amount
)
:
if
amount
>
0
and
amount
<=
self
.
__balance
:
self
.
__balance
-=
amount
else
:
print
(
"Invalid withdrawal"
)
account
=
BankAccount
(
1000
)
print
(
account
.
get_balance
(
)
)
# 1000
account
.
deposit
(
500
)
print
(
account
.
get_balance
(
)
)
# 1500
# Cannot access directly
# print(account.__balance) # Error
# account.__balance = 0 # Creates new variable, doesn't modify private
# Use @property for cleaner access
class
Circle
:
def
__init__
(
self
,
radius
)
:
self
.
__radius
=
radius
@property
def
radius
(
self
)
:
return
self
.
__radius
@radius
.
setter
def
radius
(
self
,
value
)
:
if
value
>
0
:
self
.
__radius
=
value
circle
=
Circle
(
5
)
print
(
circle
.
radius
)
# 5
circle
.
radius
=
10
# Uses setter
Use __ for real privacy, _ for convention
@property decorator allows attribute-like access
26. ABSTRACTION
What is it?
Abstraction hides complex implementation and shows only essential features.
Why is it used?
To simplify interface and make code easier to use.
Key Points
Abstract base class: defines interface but not full implementation
Abstract methods: must be implemented by subclasses
Use ABC (Abstract Base Class) from abc module
Prevents instantiation of abstract class
Forces subclasses to implement specific methods
Example
python
Important Notes
from
abc
import
ABC
,
abstractmethod
class
Shape
(
ABC
)
:
# Abstract base class
@abstractmethod
def
area
(
self
)
:
pass
@abstractmethod
def
perimeter
(
self
)
:
pass
def
description
(
self
)
:
return
f"Area:
{
self
.
area
(
)
}
, Perimeter:
{
self
.
perimeter
(
)
}
"
class
Circle
(
Shape
)
:
def
__init__
(
self
,
radius
)
:
self
.
radius
=
radius
def
area
(
self
)
:
return
3.14
*
self
.
radius
**
2
def
perimeter
(
self
)
:
return
2
*
3.14
*
self
.
radius
class
Rectangle
(
Shape
)
:
def
__init__
(
self
,
width
,
height
)
:
self
.
width
=
width
self
.
height
=
height
def
area
(
self
)
:
return
self
.
width
*
self
.
height
def
perimeter
(
self
)
:
return
2
*
(
self
.
width
+
self
.
height
)
# Cannot instantiate abstract class
# shape = Shape() # Error
# Must implement all abstract methods
circle
=
Circle
(
5
)
print
(
circle
.
area
(
)
)
# 78.5
# Cannot instantiate Shape, only subclasses
Abstract classes define contract/interface
Subclasses must implement all abstract methods
27. ITERATORS
What is it?
Iterators are objects that allow you to loop through collections one item at a time.
Why is it used?
For efficient memory usage with large collections.
Key Points
Iterator has
iter
() and
next
() methods
iter
() returns iterator object itself
next
() returns next item, raises StopIteration when done
for loop uses iterators internally
Generators are simple way to create iterators
Example
python
Important Notes
Generators are easier way to create iterators
yield makes function a generator
Iterators save memory for large collections
# Creating iterator
class
CountUp
:
def
__init__
(
self
,
max
)
:
self
.
max
=
max
self
.
current
=
0
def
__iter__
(
self
)
:
return
self
def
__next__
(
self
)
:
if
self
.
current
<
self
.
max
:
self
.
current
+=
1
return
self
.
current
else
:
raise
StopIteration
counter
=
CountUp
(
3
)
for
num
in
counter
:
print
(
num
)
# 1, 2, 3
# Generator (simpler iterator)
def
count_up
(
max
)
:
current
=
0
while
current
<
max
:
current
+=
1
yield
current
for
num
in
count_up
(
3
)
:
print
(
num
)
# 1, 2, 3
# Using iter() and next()
numbers
=
[
1
,
2
,
3
]
iterator
=
iter
(
numbers
)
print
(
next
(
iterator
)
)
# 1
print
(
next
(
iterator
)
)
# 2
PART 5: ERROR HANDLING
28. EXCEPTION HANDLING
What is it?
Exception handling catches and handles errors without stopping the program.
Why is it used?
To write robust code that gracefully handles errors.
Key Points
try: Code that might raise error
except: Handle specific error
else: Code runs if no error
finally: Code always runs
raise: Manually raise error
Multiple except blocks for different errors
Example
python
# Basic try-except
try
:
x
=
10
/
0
except
ZeroDivisionError
:
print
(
"Cannot divide by zero"
)
# Multiple except blocks
try
:
x
=
int
(
"abc"
)
except
ValueError
:
print
(
"Invalid value"
)
except
TypeError
:
print
(
"Type error"
)
# Try-except-else
try
:
x
=
10
/
2
except
ZeroDivisionError
:
print
(
"Cannot divide by zero"
)
else
:
print
(
f"Result:
{
x
}
"
)
# Runs if no error
# Try-except-finally
try
:
file
=
open
(
"data.txt"
)
content
=
file
.
read
(
)
except
FileNotFoundError
:
print
(
"File not found"
)
finally
:
# Always runs, cleanup code here
try
:
file
.
close
(
)
except
:
pass
# Catching all exceptions (not recommended)
try
:
x
=
10
/
0
except
Exception
as
e
:
print
(
f"Error:
{
e
}
"
)
# Raising exceptions
def
validate_age
(
age
)
:
if
age
<
0
:
raise
ValueError
(
"Age cannot be negative"
)
return
age
Important Notes
Always catch specific exceptions, not generic Exception
Use finally for cleanup (closing files, connections)
Don't silently ignore errors with empty except
29. BUILT-IN EXCEPTIONS
What is it?
Python has predefined exception classes for common errors.
Why is it used?
To handle specific error types appropriately.
Key Points
ValueError: Invalid value for operation
TypeError: Wrong data type
IndexError: Index out of range
KeyError: Dictionary key not found
AttributeError: Object has no attribute
FileNotFoundError: File doesn't exist
ZeroDivisionError: Division by zero
ImportError: Cannot import module
NameError: Variable not defined
Example
try
:
validate_age
(
-
5
)
except
ValueError
as
e
:
print
(
f"Invalid:
{
e
}
"
)
python
# IndexError
try
:
lst
=
[
1
,
2
,
3
]
print
(
lst
[
10
]
)
except
IndexError
:
print
(
"Index out of range"
)
# KeyError
try
:
person
=
{
"name"
:
"Raj"
}
print
(
person
[
"age"
]
)
except
KeyError
:
print
(
"Key not found"
)
# ValueError
try
:
age
=
int
(
"twenty-five"
)
except
ValueError
:
print
(
"Cannot convert to integer"
)
# TypeError
try
:
result
=
"hello"
+
5
except
TypeError
:
print
(
"Cannot add string and integer"
)
# AttributeError
try
:
x
=
"hello"
print
(
x
.
invalid_method
(
)
)
except
AttributeError
:
print
(
"Attribute not found"
)
# FileNotFoundError
try
:
with
open
(
"nonexistent.txt"
)
:
pass
except
FileNotFoundError
:
print
(
"File not found"
)
# NameError
try
:
print
(
undefined_variable
)
except
NameError
:
print
(
"Variable not defined"
)
Important Notes
Use specific exception types, not generic Exception
Exception hierarchy: Exception is parent of most
30. USER-DEFINED EXCEPTIONS
What is it?
Custom exception classes created by inheriting from Exception class.
Why is it used?
To create specific, meaningful errors for your application.
Key Points
Inherit from Exception class
Override
init
() and
str
() methods
Raise custom exceptions with raise keyword
Can add custom attributes and methods
Example
# ZeroDivisionError
try
:
x
=
10
/
0
except
ZeroDivisionError
:
print
(
"Cannot divide by zero"
)
python
# Simple custom exception
class
InvalidAgeError
(
Exception
)
:
pass
def
validate_age
(
age
)
:
if
age
<
0
:
raise
InvalidAgeError
(
"Age cannot be negative"
)
if
age
>
150
:
raise
InvalidAgeError
(
"Age is unrealistic"
)
return
age
try
:
validate_age
(
-
5
)
except
InvalidAgeError
as
e
:
print
(
f"Error:
{
e
}
"
)
# Custom exception with attributes
class
InsufficientBalanceError
(
Exception
)
:
def
__init__
(
self
,
balance
,
requested
)
:
self
.
balance
=
balance
self
.
requested
=
requested
self
.
message
=
f"Cannot withdraw
{
requested
}
. Balance is
{
balance
}
"
super
(
)
.
__init__
(
self
.
message
)
class
BankAccount
:
def
__init__
(
self
,
balance
)
:
self
.
balance
=
balance
def
withdraw
(
self
,
amount
)
:
if
amount
>
self
.
balance
:
raise
InsufficientBalanceError
(
self
.
balance
,
amount
)
self
.
balance
-=
amount
account
=
BankAccount
(
100
)
try
:
account
.
withdraw
(
200
)
except
InsufficientBalanceError
as
e
:
print
(
f"Error:
{
e
.
message
}
"
)
# Exception hierarchy
class
ValidationError
(
Exception
)
:
pass
class
EmptyFieldError
(
ValidationError
)
:
pass
Important Notes
Custom exceptions should inherit from Exception
Use descriptive names ending with "Error"
Include helpful error messages
PART 6: FILE HANDLING
31. FILE OPERATIONS
What is it?
Reading, writing, and manipulating files on your computer.
Why is it used?
To store and retrieve data persistently.
Key Points
open() function opens files
Modes: "r" (read), "w" (write), "a" (append), "x" (create)
read() reads entire file
readline() reads one line
readlines() reads all lines as list
write() writes to file
close() closes file (or use with statement)
with statement auto-closes file
Example
class
InvalidFormatError
(
ValidationError
)
:
pass
python
Important Notes
Always use with statement for automatic closing
Don't forget to strip() when reading lines to remove \n
Be careful with "w" mode - it overwrites existing content
32. OS MODULE
What is it?
Module for interacting with operating system (file system, environment, etc.).
Why is it used?
To manage files, directories, and system operations.
Key Points
# Writing to file
with
open
(
"data.txt"
,
"w"
)
as
file
:
file
.
write
(
"Hello World\n"
)
file
.
write
(
"Python is great\n"
)
# Reading entire file
with
open
(
"data.txt"
,
"r"
)
as
file
:
content
=
file
.
read
(
)
print
(
content
)
# Reading line by line
with
open
(
"data.txt"
,
"r"
)
as
file
:
for
line
in
file
:
print
(
line
.
strip
(
)
)
# Reading all lines as list
with
open
(
"data.txt"
,
"r"
)
as
file
:
lines
=
file
.
readlines
(
)
print
(
lines
[
0
]
)
# Appending to file
with
open
(
"data.txt"
,
"a"
)
as
file
:
file
.
write
(
"New line\n"
)
# Checking if file exists
import
os
if
os
.
path
.
exists
(
"data.txt"
)
:
print
(
"File exists"
)
# Deleting file
os
.
remove
(
"data.txt"
)
os.getcwd(): Get current directory
os.chdir(): Change directory
os.listdir(): List files in directory
os.mkdir(): Create directory
os.makedirs(): Create nested directories
os.remove(): Delete file
os.rmdir(): Delete empty directory
os.path.exists(): Check if exists
os.path.isfile(): Check if file
os.path.isdir(): Check if directory
os.rename(): Rename file
Example
python
Important Notes
os.path module handles cross-platform paths
Use os.path.join() for cross-platform compatibility
33. PATHLIB MODULE
What is it?
Modern object-oriented way to work with file paths.
Why is it used?
More readable and cross-platform than os.path.
Key Points
Path object represents file or directory
Works cross-platform (Windows, Mac, Linux)
import
os
# Get and change directory
print
(
os
.
getcwd
(
)
)
# Current directory
os
.
chdir
(
"/home/user"
)
# List files in directory
files
=
os
.
listdir
(
"."
)
print
(
files
)
# Create directory
os
.
mkdir
(
"new_folder"
)
os
.
makedirs
(
"path/to/folder"
)
# Nested
# Check file/directory
print
(
os
.
path
.
exists
(
"data.txt"
)
)
print
(
os
.
path
.
isfile
(
"data.txt"
)
)
print
(
os
.
path
.
isdir
(
"folder"
)
)
# Delete
os
.
remove
(
"data.txt"
)
# Delete file
os
.
rmdir
(
"empty_folder"
)
# Delete empty folder
# Rename
os
.
rename
(
"old_name.txt"
,
"new_name.txt"
)
# Path operations
print
(
os
.
path
.
join
(
"folder"
,
"file.txt"
)
)
# Join paths
print
(
os
.
path
.
basename
(
"folder/file.txt"
)
)
# file.txt
print
(
os
.
path
.
dirname
(
"folder/file.txt"
)
)
# folder
Methods: exists(), is_file(), is_dir(), mkdir(), unlink(), rmdir()
String representation with str()
Joining paths with / operator
Example
Important Notes
pathlib is more Pythonic than os.path
/ operator for joining paths is cleaner
python
from
pathlib
import
Path
# Creating Path objects
p
=
Path
(
"data.txt"
)
p
=
Path
(
"folder/subfolder"
)
p
=
Path
(
"."
)
# Current directory
p
=
Path
.
home
(
)
# Home directory
# Path operations
print
(
p
.
exists
(
)
)
# Check exists
print
(
p
.
is_file
(
)
)
# Check if file
print
(
p
.
is_dir
(
)
)
# Check if directory
print
(
p
.
name
)
# Filename
print
(
p
.
parent
)
# Parent directory
print
(
p
.
suffix
)
# File extension
# Creating paths with /
new_path
=
Path
(
"folder"
)
/
"subfolder"
/
"file.txt"
# File operations
p
=
Path
(
"test.txt"
)
p
.
write_text
(
"Hello"
)
# Write to file
content
=
p
.
read_text
(
)
# Read from file
# Directory operations
folder
=
Path
(
"new_folder"
)
folder
.
mkdir
(
exist_ok
=
True
)
# Create if not exists
folder
.
rmdir
(
)
# Delete empty folder
# Listing files
folder
=
Path
(
"."
)
txt_files
=
list
(
folder
.
glob
(
"*.txt"
)
)
all_files
=
list
(
folder
.
rglob
(
"*"
)
)
# Recursive
glob() for pattern matching
PART 7: MODULES AND IMPORTS
34. MODULES AND PACKAGES
What is it?
Modules are .py files with code. Packages are folders containing modules.
Why is it used?
To organize code, reuse code, and avoid naming conflicts.
Key Points
Module: Single .py file
Package: Folder with
init
.py
import statement loads module
from...import imports specific items
Can import with alias: import X as Y
name
is "
main
" when file runs directly
Example
python
Important Notes
Avoid import * to prevent namespace pollution
Use if
name
== "
main
" for test code
Organize large projects into packages
# Importing entire module
import
math
print
(
math
.
pi
)
# 3.14159
print
(
math
.
sqrt
(
16
)
)
# 4
# Importing specific item
from
math
import
sqrt
,
pi
print
(
sqrt
(
16
)
)
print
(
pi
)
# Importing with alias
import
numpy
as
np
from
collections
import
defaultdict
as
dd
# Importing everything (not recommended)
from
math
import
*
# __name__ variable
if
__name__
==
"__main__"
:
print
(
"Running directly"
)
else
:
print
(
"Imported as module"
)
# Package import
from
package
.
module
import
function
from
package
import
module
# Creating module
# my_module.py
# def greet(name):
# return f"Hello {name}"
# Using module
import
my_module
my_module
.
greet
(
"Raj"
)
35. COMMON MODULES
What is it?
Frequently used built-in modules that come with Python.
Why is it used?
To avoid writing code from scratch for common tasks.
Key Points
math: Mathematical functions
random: Generate random numbers/choices
datetime: Work with dates and times
json: JSON serialization/deserialization
sys: System parameters and functions
time: Time-related functions
collections: Specialized data structures
itertools: Iterator functions
Example
python
Important Notes
Python has huge standard library
Check docs for complete list of modules
# Math module
import
math
print
(
math
.
sqrt
(
16
)
)
# 4
print
(
math
.
ceil
(
4.3
)
)
# 5
print
(
math
.
floor
(
4.7
)
)
# 4
print
(
math
.
sin
(
math
.
pi
/
2
)
)
# 1
# Random module
import
random
print
(
random
.
randint
(
1
,
10
)
)
# Random int
print
(
random
.
choice
(
[
1
,
2
,
3
]
)
)
# Random choice
print
(
random
.
random
(
)
)
# 0 to 1
print
(
random
.
sample
(
[
1
,
2
,
3
,
4
]
,
2
)
)
# 2 random items
# Datetime module
from
datetime
import
datetime
,
timedelta
now
=
datetime
.
now
(
)
print
(
now
)
future
=
now
+
timedelta
(
days
=
7
)
print
(
future
)
# JSON module
import
json
data
=
{
"name"
:
"Raj"
,
"age"
:
25
}
json_str
=
json
.
dumps
(
data
)
# Dict to JSON string
parsed
=
json
.
loads
(
json_str
)
# JSON string to dict
# Sys module
import
sys
print
(
sys
.
version
)
# Python version
print
(
sys
.
platform
)
# Operating system
print
(
sys
.
exit
(
)
)
# Exit program
# Time module
import
time
start
=
time
.
time
(
)
time
.
sleep
(
1
)
end
=
time
.
time
(
)
print
(
f"Took
{
end
-
start
}
seconds"
)
PART 8: DATA SCIENCE LIBRARIES
36. NUMPY
What is it?
Numerical Python library for array operations and mathematical calculations.
Why is it used?
Efficient operations on large arrays of numbers.
Key Points
ndarray: N-dimensional array
Faster than lists for numerical operations
Vectorized operations (element-wise without loops)
Mathematical functions: sin, cos, sqrt, log, etc.
Linear algebra operations
Random number generation
Example
python
Important Notes
NumPy arrays are much faster than lists
All operations are element-wise
Perfect for scientific computing
37. PANDAS
What is it?
Data manipulation and analysis library. Works with tabular data (like Excel).
import
numpy
as
np
# Creating arrays
arr
=
np
.
array
(
[
1
,
2
,
3
,
4
,
5
]
)
arr_2d
=
np
.
array
(
[
[
1
,
2
,
3
]
,
[
4
,
5
,
6
]
]
)
# Creating special arrays
zeros
=
np
.
zeros
(
(
3
,
3
)
)
# 3x3 array of zeros
ones
=
np
.
ones
(
(
2
,
4
)
)
# 2x4 array of ones
range_arr
=
np
.
arange
(
0
,
10
,
2
)
# 0, 2, 4, 6, 8
linspace
=
np
.
linspace
(
0
,
1
,
5
)
# 5 values from 0 to 1
# Array operations
arr
=
np
.
array
(
[
1
,
2
,
3
,
4
]
)
print
(
arr
+
10
)
# [11, 12, 13, 14]
print
(
arr
*
2
)
# [2, 4, 6, 8]
print
(
arr
**
2
)
# [1, 4, 9, 16]
# Statistical functions
print
(
np
.
mean
(
arr
)
)
# Average
print
(
np
.
std
(
arr
)
)
# Standard deviation
print
(
np
.
min
(
arr
)
,
np
.
max
(
arr
)
)
# Min/Max
print
(
np
.
sum
(
arr
)
)
# Sum
# Array indexing and slicing
arr_2d
=
np
.
array
(
[
[
1
,
2
,
3
]
,
[
4
,
5
,
6
]
,
[
7
,
8
,
9
]
]
)
print
(
arr_2d
[
0
,
1
]
)
# Element at row 0, col 1 = 2
print
(
arr_2d
[
1
,
:
]
)
# Row 1 = [4, 5, 6]
print
(
arr_2d
[
:
,
0
]
)
# Column 0 = [1, 4, 7]
# Random numbers
print
(
np
.
random
.
rand
(
5
)
)
# 5 random floats 0-1
print
(
np
.
random
.
randint
(
1
,
10
,
5
)
)
# 5 random ints 1-10
Why is it used?
For data cleaning, transformation, and analysis.
Key Points
DataFrame: Table-like structure with rows/columns
Series: One-dimensional array with labels
Read/write CSV, Excel, SQL, JSON
Handle missing data
Filtering and sorting
Grouping and aggregation
Example
python
Important Notes
DataFrames are similar to SQL tables
Perfect for data preprocessing
import
pandas
as
pd
# Creating DataFrame
data
=
{
"name"
:
[
"Raj"
,
"Ali"
,
"Sara"
]
,
"age"
:
[
25
,
30
,
28
]
,
"salary"
:
[
50000
,
60000
,
55000
]
}
df
=
pd
.
DataFrame
(
data
)
print
(
df
)
# Reading data
df
=
pd
.
read_csv
(
"data.csv"
)
df
=
pd
.
read_excel
(
"data.xlsx"
)
# Basic info
print
(
df
.
shape
)
# (rows, columns)
print
(
df
.
head
(
)
)
# First 5 rows
print
(
df
.
tail
(
)
)
# Last 5 rows
print
(
df
.
info
(
)
)
# Column info
print
(
df
.
describe
(
)
)
# Statistics
# Selecting data
print
(
df
[
"name"
]
)
# Select column
print
(
df
[
[
"name"
,
"age"
]
]
)
# Select multiple columns
print
(
df
.
loc
[
0
]
)
# Row by label
print
(
df
.
iloc
[
0
]
)
# Row by index
print
(
df
[
df
[
"age"
]
>
25
]
)
# Filter rows
# Modifying data
df
[
"bonus"
]
=
df
[
"salary"
]
*
0.1
# Add column
df
.
drop
(
"bonus"
,
axis
=
1
)
# Drop column
df
.
rename
(
columns
=
{
"age"
:
"years"
}
)
# Rename column
# Grouping
grouped
=
df
.
groupby
(
"age"
)
.
sum
(
)
# Writing data
df
.
to_csv
(
"output.csv"
)
df
.
to_excel
(
"output.xlsx"
)
Very popular in data science
38. MATPLOTLIB
What is it?
Plotting and visualization library for creating graphs and charts.
Why is it used?
To visualize data and create publication-quality figures.
Key Points
pyplot: Simple interface for plotting
plot(): Line graph
scatter(): Scatter plot
bar(): Bar chart
hist(): Histogram
pie(): Pie chart
Customizable: colors, labels, legends, etc.
Example
python
Important Notes
Always use plt.show() to display plots
Can save plots: plt.savefig("plot.png")
import
matplotlib
.
pyplot
as
plt
# Line plot
x
=
[
1
,
2
,
3
,
4
,
5
]
y
=
[
1
,
4
,
9
,
16
,
25
]
plt
.
plot
(
x
,
y
)
plt
.
xlabel
(
"X axis"
)
plt
.
ylabel
(
"Y axis"
)
plt
.
title
(
"My Plot"
)
plt
.
show
(
)
# Scatter plot
plt
.
scatter
(
x
,
y
)
plt
.
show
(
)
# Bar chart
categories
=
[
"A"
,
"B"
,
"C"
,
"D"
]
values
=
[
10
,
24
,
36
,
18
]
plt
.
bar
(
categories
,
values
)
plt
.
show
(
)
# Histogram
data
=
[
1
,
2
,
2
,
3
,
3
,
3
,
4
,
4
,
4
,
4
,
5
]
plt
.
hist
(
data
,
bins
=
5
)
plt
.
show
(
)
# Multiple plots
fig
,
axes
=
plt
.
subplots
(
2
,
2
)
# 2x2 grid
axes
[
0
,
0
]
.
plot
(
[
1
,
2
,
3
]
)
axes
[
0
,
1
]
.
scatter
(
[
1
,
2
,
3
]
,
[
1
,
2
,
3
]
)
axes
[
1
,
0
]
.
bar
(
[
1
,
2
]
,
[
3
,
4
]
)
axes
[
1
,
1
]
.
hist
(
[
1
,
2
,
2
,
3
,
3
,
3
]
)
plt
.
show
(
)
# Customization
plt
.
figure
(
figsize
=
(
10
,
6
)
)
plt
.
plot
(
x
,
y
,
'r--'
,
label
=
'Line'
)
plt
.
scatter
(
x
,
y
,
color
=
'blue'
,
label
=
'Points'
)
plt
.
legend
(
)
plt
.
grid
(
True
)
plt
.
show
(
)
Very versatile for data visualization
39. SCIKIT-LEARN
What is it?
Machine learning library for predictive analysis and data mining.
Why is it used?
To build and evaluate machine learning models easily.
Key Points
Supervised learning: Classification and regression
Unsupervised learning: Clustering, dimensionality reduction
train_test_split(): Divide data into train/test
fit(): Train model
predict(): Make predictions
score(): Evaluate model
Preprocessing utilities
Example
python
Important Notes
Always split data into train/test sets
Scaling features often improves performance
Cross-validation for better evaluation
PART 9: WEB DEVELOPMENT
40. FLASK
What is it?
Lightweight web framework for building web applications.
Why is it used?
To create web apps and APIs quickly with minimal setup.
from
sklearn
.
model_selection
import
train_test_split
from
sklearn
.
linear_model
import
LinearRegression
from
sklearn
.
datasets
import
load_iris
from
sklearn
.
tree
import
DecisionTreeClassifier
from
sklearn
.
metrics
import
accuracy_score
,
mean_squared_error
# Load data
iris
=
load_iris
(
)
X
=
iris
.
data
y
=
iris
.
target
# Split data
X_train
,
X_test
,
y_train
,
y_test
=
train_test_split
(
X
,
y
,
test_size
=
0.2
,
random_state
=
42
)
# Classification
clf
=
DecisionTreeClassifier
(
)
clf
.
fit
(
X_train
,
y_train
)
predictions
=
clf
.
predict
(
X_test
)
print
(
f"Accuracy:
{
accuracy_score
(
y_test
,
predictions
)
}
"
)
# Regression
X
=
[
[
1
]
,
[
2
]
,
[
3
]
,
[
4
]
]
y
=
[
2
,
4
,
6
,
8
]
X_train
,
X_test
,
y_train
,
y_test
=
train_test_split
(
X
,
y
)
model
=
LinearRegression
(
)
model
.
fit
(
X_train
,
y_train
)
predictions
=
model
.
predict
(
X_test
)
print
(
f"Error:
{
mean_squared_error
(
y_test
,
predictions
)
}
"
)
Key Points
Routes: Map URLs to functions
Request handling: Get data from users
Response: Send data back
Templates: HTML files with dynamic content
Decorators: @app.route() connects URL to function
Simple and flexible
Example
python
Important Notes
debug=True enables auto-reload during development
Don't use debug=True in production
Use templates for HTML rendering
from
flask
import
Flask
,
request
,
jsonify
app
=
Flask
(
__name__
)
# Basic route
@app
.
route
(
"/"
)
def
home
(
)
:
return
"Hello World"
# Route with variable
@app
.
route
(
"/user/<name>"
)
def
greet
(
name
)
:
return
f"Hello,
{
name
}
!"
# POST request
@app
.
route
(
"/add"
,
methods
=
[
"POST"
]
)
def
add
(
)
:
data
=
request
.
json
result
=
data
[
"a"
]
+
data
[
"b"
]
return
jsonify
(
{
"result"
:
result
}
)
# GET request with parameters
@app
.
route
(
"/search"
)
def
search
(
)
:
query
=
request
.
args
.
get
(
"q"
)
return
f"Searching for:
{
query
}
"
# JSON response
@app
.
route
(
"/api/data"
)
def
get_data
(
)
:
return
jsonify
(
{
"name"
:
"Raj"
,
"age"
:
25
,
"city"
:
"Delhi"
}
)
# Running app
if
__name__
==
"__main__"
:
app
.
run
(
debug
=
True
,
port
=
5000
)
41. DJANGO
What is it?
Full-featured web framework with batteries included.
Why is it used?
For large projects needing authentication, database, admin panel, etc.
Key Points
MVT: Model-View-Template architecture
ORM: Database abstraction layer
Admin panel: Automatically generated
Authentication: Built-in user management
Forms: Automated form validation
Routing: URL configuration
Migrations: Database schema versioning
Example
python
Important Notes
Django has steep learning curve but powerful
Use Django admin for CRUD operations
Perfect for complex web applications
# models.py
from
django
.
db
import
models
class
Student
(
models
.
Model
)
:
name
=
models
.
CharField
(
max_length
=
100
)
email
=
models
.
EmailField
(
)
age
=
models
.
IntegerField
(
)
def
__str__
(
self
)
:
return
self
.
name
# views.py
from
django
.
shortcuts
import
render
from
.
models
import
Student
def
student_list
(
request
)
:
students
=
Student
.
objects
.
all
(
)
return
render
(
request
,
'students.html'
,
{
'students'
:
students
}
)
def
student_detail
(
request
,
pk
)
:
student
=
Student
.
objects
.
get
(
pk
=
pk
)
return
render
(
request
,
'detail.html'
,
{
'student'
:
student
}
)
# urls.py
from
django
.
urls
import
path
from
.
import
views
urlpatterns
=
[
path
(
'students/'
,
views
.
student_list
,
name
=
'student_list'
)
,
path
(
'students/<int:pk>/'
,
views
.
student_detail
,
name
=
'student_detail'
)
,
]
# templates/students.html
# <h1>Students</h1>
# {% for student in students %}
# <p>{{ student.name }} - {{ student.email }}</p>
# {% endfor %}
42. REST APIS
What is it?
Web services that use HTTP methods to perform operations on data.
Why is it used?
To create backend services that frontend apps can communicate with.
Key Points
GET: Retrieve data
POST: Create new data
PUT/PATCH: Update data
DELETE: Remove data
Request body: Data sent to server
Response: JSON data returned
Status codes: 200 (OK), 201 (Created), 400 (Bad Request), 404 (Not Found), 500 (ServerError)
Example
python
# Using Flask
from
flask
import
Flask
,
request
,
jsonify
app
=
Flask
(
__name__
)
# In-memory data
todos
=
[
{
"id"
:
1
,
"title"
:
"Learn Python"
,
"done"
:
False
}
,
{
"id"
:
2
,
"title"
:
"Build API"
,
"done"
:
False
}
]
# GET all todos
@app
.
route
(
"/api/todos"
,
methods
=
[
"GET"
]
)
def
get_todos
(
)
:
return
jsonify
(
todos
)
# GET specific todo
@app
.
route
(
"/api/todos/<int:todo_id>"
,
methods
=
[
"GET"
]
)
def
get_todo
(
todo_id
)
:
todo
=
next
(
(
t
for
t
in
todos
if
t
[
"id"
]
==
todo_id
)
,
None
)
if
not
todo
:
return
jsonify
(
{
"error"
:
"Not found"
}
)
,
404
return
jsonify
(
todo
)
# POST new todo
@app
.
route
(
"/api/todos"
,
methods
=
[
"POST"
]
)
def
create_todo
(
)
:
data
=
request
.
json
new_todo
=
{
"id"
:
len
(
todos
)
+
1
,
"title"
:
data
[
"title"
]
,
"done"
:
False
}
todos
.
append
(
new_todo
)
return
jsonify
(
new_todo
)
,
201
# PUT update todo
@app
.
route
(
"/api/todos/<int:todo_id>"
,
methods
=
[
"PUT"
]
)
def
update_todo
(
todo_id
)
:
todo
=
next
(
(
t
for
t
in
todos
if
t
[
"id"
]
==
todo_id
)
,
None
)
if
not
todo
:
return
jsonify
(
{
"error"
:
"Not found"
}
)
,
404
data
=
request
.
json
todo
.
update
(
data
)
return
jsonify
(
todo
)
Important Notes
RESTful APIs are stateless
Use correct HTTP methods for operations
Always return appropriate status codes
Validate input on backend
PART 10: SPECIAL TOPICS
43. LIST SLICING AND ADVANCED INDEXING
What is it?
Advanced techniques for extracting parts of sequences.
Why is it used?
Efficient way to get portions of lists, strings, tuples without loops.
Key Points
Syntax: seq[start:stop:step]
start: Beginning index (inclusive)
stop: Ending index (exclusive)
step: Increment
Negative indices: count from end
Omit values to use defaults
Example
# DELETE todo
@app
.
route
(
"/api/todos/<int:todo_id>"
,
methods
=
[
"DELETE"
]
)
def
delete_todo
(
todo_id
)
:
global
todos
todos
=
[
t
for
t
in
todos
if
t
[
"id"
]
!=
todo_id
]
return
""
,
204
if
__name__
==
"__main__"
:
app
.
run
(
debug
=
True
)
python
Important Notes
Slicing creates new object, doesn't modify original
Negative step reverses sequences
44. STRINGS: FORMATTING AND METHODS
What is it?
Advanced string operations including formatting and text manipulation.
Why is it used?
To create formatted output and manipulate text efficiently.
Key Points
f-strings: f"Value: {x}"
.format(): "Value: {}".format(x)
%-formatting: "Value: %d" % x
String methods: upper(), lower(), strip(), split(), replace(), find()
text
=
"Hello World"
numbers
=
[
0
,
1
,
2
,
3
,
4
,
5
,
6
,
7
,
8
,
9
]
# Basic slicing
print
(
text
[
0
:
5
]
)
# Hello
print
(
text
[
6
:
11
]
)
# World
print
(
numbers
[
2
:
5
]
)
# [2, 3, 4]
# Negative indexing
print
(
text
[
-
5
:
]
)
# World (last 5 chars)
print
(
numbers
[
-
3
:
]
)
# [7, 8, 9]
# Step
print
(
numbers
[
:
:
2
]
)
# [0, 2, 4, 6, 8] - every 2nd
print
(
numbers
[
1
:
:
2
]
)
# [1, 3, 5, 7, 9] - every 2nd starting from 1
print
(
numbers
[
:
:
-
1
]
)
# [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] - reverse
# Omitting values
print
(
numbers
[
:
5
]
)
# [0, 1, 2, 3, 4] - from start to 5
print
(
numbers
[
5
:
]
)
# [5, 6, 7, 8, 9] - from 5 to end
print
(
numbers
[
:
:
]
)
# [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] - entire list
# 2D slicing
matrix
=
[
[
1
,
2
,
3
]
,
[
4
,
5
,
6
]
,
[
7
,
8
,
9
]
]
print
(
matrix
[
0
:
2
]
)
# [[1, 2, 3], [4, 5, 6]]
print
(
matrix
[
:
:
2
]
)
# [[1, 2, 3], [7, 8, 9]]
String is immutable: methods return new string
Escape sequences: \n (newline), \t (tab), \ (backslash)
Example
Important Notes
F-strings are most modern and readable
All string methods return new string
Use escape sequences for special characters
python
# F-strings
name
=
"Raj"
age
=
25
print
(
f"Name:
{
name
}
, Age:
{
age
}
"
)
print
(
f"Name:
{
name
.
upper
(
)
}
"
)
print
(
f"Math:
{
5
+
3
}
"
)
# Format method
print
(
"Name: {}, Age: {}"
.
format
(
name
,
age
)
)
print
(
"Name: {name}, Age: {age}"
.
format
(
name
=
name
,
age
=
age
)
)
print
(
"Number: {:.2f}"
.
format
(
3.14159
)
)
# 3.14
# %-formatting
print
(
"Name: %s, Age: %d"
%
(
name
,
age
)
)
# String methods
text
=
" Hello World "
print
(
text
.
strip
(
)
)
# Hello World (remove whitespace)
print
(
text
.
upper
(
)
)
# HELLO WORLD
print
(
text
.
lower
(
)
)
# hello world
print
(
text
.
replace
(
"World"
,
"Python"
)
)
# Hello Python
print
(
text
.
split
(
)
)
# ['Hello', 'World']
print
(
"-"
.
join
(
[
'a'
,
'b'
,
'c'
]
)
)
# a-b-c
print
(
text
.
find
(
"World"
)
)
# 8
print
(
text
.
startswith
(
"Hello"
)
)
# True
print
(
text
.
endswith
(
"World"
)
)
# True
print
(
text
.
count
(
"l"
)
)
# 3
# Escape sequences
print
(
"Line 1\nLine 2"
)
# Newline
print
(
"Col1\tCol2"
)
# Tab
print
(
"Path: C:\\Users\\Raj"
)
# Backslash
print
(
'He said "Hello"'
)
# Quote inside
45. GENERATORS AND YIELD
What is it?
Functions that generate values one at a time using yield keyword, creating iterators.
Why is it used?
Memory-efficient way to create iterators for large sequences.
Key Points
yield keyword creates generator
Generator pauses and resumes execution
Uses memory only for one item at a time
Can use in for loops
next() moves to next value
StopIteration raised when done
Example
python
Important Notes
Generators save memory for large sequences
Generator expressions look like list comprehension but use ()
Use when you need to process large data
# Basic generator
def
count_up
(
max
)
:
current
=
0
while
current
<
max
:
current
+=
1
yield
current
for
num
in
count_up
(
5
)
:
print
(
num
)
# 1, 2, 3, 4, 5
# Generator with multiple yields
def
fibonacci
(
n
)
:
a
,
b
=
0
,
1
count
=
0
while
count
<
n
:
yield
a
a
,
b
=
b
,
a
+
b
count
+=
1
for
fib
in
fibonacci
(
5
)
:
print
(
fib
)
# 0, 1, 1, 2, 3
# Using next() with generator
gen
=
(
x
**
2
for
x
in
range
(
5
)
)
print
(
next
(
gen
)
)
# 0
print
(
next
(
gen
)
)
# 1
print
(
next
(
gen
)
)
# 4
# Generator expression (like list comprehension)
gen
=
(
x
*
2
for
x
in
range
(
5
)
)
# Note: () not []
result
=
list
(
gen
)
# [0, 2, 4, 6, 8]
# Reading file line by line
def
read_large_file
(
file_path
)
:
with
open
(
file_path
)
as
file
:
for
line
in
file
:
yield
line
.
strip
(
)
# for line in read_large_file("large_file.txt"):
# print(line)
46. TYPE HINTS AND ANNOTATIONS
What is it?
Adding type information to code for better documentation and error checking.
Why is it used?
To make code clearer and catch type-related errors earlier.
Key Points
Python is dynamically typed by default
Type hints are optional and don't enforce types
Used with function parameters and return values
Helps IDEs provide better autocompletion
Tools like mypy can check types statically
Example
python
Important Notes
Type hints are not enforced at runtime
Use tools like mypy for static type checking
# Basic type hints
def
add
(
a
:
int
,
b
:
int
)
-
>
int
:
return
a
+
b
def
greet
(
name
:
str
)
-
>
str
:
return
f"Hello,
{
name
}
"
# Multiple types
def
process
(
value
:
int
|
str
)
-
>
None
:
print
(
value
)
# Lists and collections
from
typing
import
List
,
Dict
,
Tuple
,
Optional
def
process_list
(
items
:
List
[
int
]
)
-
>
int
:
return
sum
(
items
)
def
get_person
(
)
-
>
Dict
[
str
,
str
]
:
return
{
"name"
:
"Raj"
,
"city"
:
"Delhi"
}
def
get_point
(
)
-
>
Tuple
[
int
,
int
]
:
return
(
10
,
20
)
# Optional (can be None)
def
find_user
(
id
:
int
)
-
>
Optional
[
str
]
:
if
id
>
0
:
return
"User found"
return
None
# Default values with hints
def
power
(
x
:
int
,
n
:
int
=
2
)
-
>
int
:
return
x
**
n
# Class with type hints
class
Student
:
def
__init__
(
self
,
name
:
str
,
age
:
int
)
-
>
None
:
self
.
name
=
name
self
.
age
=
age
def
get_info
(
self
)
-
>
str
:
return
f"
{
self
.
name
}
is
{
self
.
age
}
years old"
Type hints make code more self-documenting
QUICK REFERENCE
Common Mistakes to Avoid
1.
Forgetting colon after if/for/def/class
Wrong: if x > 5 print("yes")
Right: if x > 5: print("yes")
2.
Inconsistent indentation
Python is indentation-sensitive
Use 4 spaces consistently
3.
Modifying list while iterating
Use list comprehension or copy list first
4.
Mutable default arguments
Wrong: def func(lst=[])
Right: def func(lst=None): if lst is None: lst = []
5.
Comparing strings with ==, not is
is checks identity (same object)
== checks equality (same value)
6.
Forgetting self in class methods
Every method needs self as first parameter
7.
Using global without need
Avoid globals when possible
Use function parameters instead
8.
Not closing files
Always use with statement: with open(...) as f:
9.
Off-by-one errors in loops
range(5) goes 0, 1, 2, 3, 4 (not including 5)
list[5] is 6th item (0-indexed)
10.
Bare except clause
Catches all exceptions, including KeyboardInterrupt
Use specific exception types
Quick Commands
python
# Type checking
type
(
variable
)
isinstance
(
variable
,
type
)
# Length
len
(
sequence
)
# Convert types
int
(
"5"
)
str
(
123
)
list
(
"abc"
)
dict
(
[
(
"a"
,
1
)
,
(
"b"
,
2
)
]
)
# Check membership
item
in
sequence
# Sort
sorted
(
sequence
)
sequence
.
sort
(
)
# Reverse
reversed
(
sequence
)
sequence
.
reverse
(
)
# Enumerate
for
index
,
item
in
enumerate
(
sequence
)
:
pass
# Zip
for
a
,
b
in
zip
(
list1
,
list2
)
:
pass
# All/Any
all
(
condition
for
item
in
sequence
)
any
(
condition
for
item
in
sequence
)
# Min/Max
min
(
sequence
)
max
(
sequence
)
# Sum
sum
(
sequence
)
# Absolute value
abs
(
-
5
)
NEXT STEPS
1.
Practice: Write small programs daily
2.
Read code: Study open source projects
3.
Build: Create real projects (web app, data analysis, etc.)
4.
Test: Learn unit testing (unittest, pytest)
5.
Deploy: Learn to deploy applications
6.
Specialize: Choose a path (web dev, data science, automation, etc.)
# Round
round
(
3.14159
,
2
)
# Power
pow
(
2
,
3
)
