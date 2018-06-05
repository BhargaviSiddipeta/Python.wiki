Welcome to the Python wiki!

Name : Bhargavi Reddy Siddipeta
Class Id : 34


# ICP 1 

## Aim: Differences between Python 2 and Python 3

### 1. Division Operator

## Example 

print 7 / 5

print -7 / 5   
 
'''
Output in Python 2.x

1
-2
Output in Python 3.x :

1.4
-1.4
 
### 2. print function

The print function in Python 2.x is replaced by print() function in Python 3.x, to print in Python 3.x an extra pair of parenthesis is required.

## Example

print 'Hello, Geeks'      # Python 3.x doesn't support

print('Hope You like these facts')
 
### 3. Unicode

In Python 2, implicit str type is ASCII. But in Python 3.x implicit str type is Unicode.

## Example

print(type('default string '))

print(type(b'string with b '))
 
'''
Output in Python 2.x (Bytes is same as str)
<type 'str'>
<type 'str'>
 
Output in Python 3.x (Bytes and str are different)
<class 'str'>
<class 'bytes'>
'''

### 4. xrange

xrange() of Python 2.x doesn’t exist in Python 3.x. In Python 2.x, range returns a list i.e. range(3) returns [0, 1, 2] while xrange returns a xrange object i. e., xrange(3) returns iterator object which work similar to Java iterator and generates number when needed

### 5. Error handling

Error Handling:

There is a small change in error handling in both versions. In python 3.x, ‘as’ keyword is required.

try:
    trying_to_check_error
except NameError, err:
    print err, 'Error Caused'   # Would not work in Python 3.x
 
'''
Output in Python 2.x:
name 'trying_to_check_error' is not defined Error Caused
 
Output in Python 3.x :
File "a.py", line 3
    except NameError, err:
                    ^
SyntaxError: invalid syntax
'''
Run on IDE
try:
     trying_to_check_error
except NameError as err: # 'as' is needed in Python 3.x
     print (err, 'Error Caused')
 
'''
Output in Python 2.x:
(NameError("name 'trying_to_check_error' is not defined",), 'Error Caused')
 
Output in Python 3.x :
name 'trying_to_check_error' is not defined Error Caused
'''


## Aim: To get python version

![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/verPNG.PNG)


## To print name in reverse order

### Code
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/name.PNG)

### Output
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/nameresult.PNG)


## To get remainder and quotient of user input

### Code
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/num1.PNG)

### Output
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/num2.PNG)



## Guess a number at random

### Code
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/randomguess1.PNG)

### Output
![](https://github.com/BhargaviSiddipeta/Python/blob/master/ICP/ICP_1/random2.PNG)