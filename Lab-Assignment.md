# Welcome to Lab Assignment Wiki!!!

Team : 8


Name : Bhargavi Reddy Siddipeta


Class Id: 32

Name : Sandeep


Class Id : 22

# Assignment 3:

<a href="https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3"> Source Code</a>


## Task 1:

To Implement the Logistic regression on a new data set and compare result by changing hyper parameters.

Used Breast cancer dataset in this case

### Code snippet:
![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/code.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/2_3.png)

### Accuracy:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/2_1.png)

### TensorBoard:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/2_2.PNG)

### Observations:


![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/obs1.PNG)

It is evident that the optimized case is for 

RMSOptimizer for learning rate=0.001

## Task 2:


To Implement the Word Embeddings on a new data set and compare result by changing hyper parameters.

### Code snippet:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/code.PNG)

### Loss:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/2.png)

### Output:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/3.PNG)

### TensorBoard:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/tensor.PNG)

### Observations:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_3/Documentation/obs2.PNG)


From above observations we can see that AdamOptimizer for step size 10 and learning rate =0.001 gives minimum loss

<a href=": https://youtu.be/YQfP9Jki_Ps">Video</a>

# Assignment 2:


<a href="https://github.com/BhargaviSiddipeta/Python/tree/master/LAB/Lab_2/Source/LAB%232"> Source Code</a>

The following assignment focus on to make one familiar with python machine learning.

Configuration

JetBrains PyCharm and Python 3.6.4

Task 1

Pick any dataset from the dataset sheet and make one prediction model using your imagination with Linear Discriminant Analysis*.

Some examples are:

a.In the report provide convincible explanations about the difference of logisticregression and Linear Discriminant Analysis.

b.You can also pick dataset of your own.

a. Explanations:

Both of the analysis method used when dependent variable is a categorical variable.

Discriminant Analysis can be applied to the situation when dependent variable had two or more category/groups and these categories/groups should be mutually exclusive. For example: We can predict people will vote for NDA or UPA on the basis of array of predictors like Age,Caste,Gender,Education etc. Essentially LDA is optimal (and often markedly more efficient) if the predictors are multivariate Gaussian.

In logistic regression analysis, dependent variable should be dichotomous and its probability or odds will be modeled based on the combination of predictors. It makes weaker assumptions about the predictors and is in this sense semi-parametric. It also performs better when class probabilities are skewed.

## OUTPUT:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/1.PNG)


![](https://raw.githubusercontent.com/BhargaviSiddipeta/Python/master/LAB/Lab_2/Documentation/8.PNG)


![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/2.PNG)

Task 2

Implement Support Vector Machineclassification,

1)Choose one of the dataset using the datasets features in the scikit-learn

2)Load the dataset

3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)

4)Apply SVC with Linear kernel

5)Apply SVC with RBF kernel

6)Report the accuracy of the model on both models separately and report their differences if there is

7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why

## OUTPUT:



Task 3

Write a program Take an Inputfile. Use the simple approach below to summarize a text file:-Read the file-Using Lemmatization, apply lemmatization on the words-Apply the bigram on the text-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)-Choose top fivebi-gramsthat has been repeated most-Go through the original text that you had in the file-Find all the sentences with those most repeated bi-grams-Extract those sentences and concatenate

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/3.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/3_1.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/4.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/5.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/7.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/8.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/9.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/11.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/12.PNG)


Task 4

Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change


![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_2/Documentation/task4.PNG)


# Assignment 1

# Goal: To get familiar with String formatting, classes and numpy and use them in writing Python code and achieve the objective

## Requirement 1
### To validate the password entered by the user. To check if the password has atleast one upper case, one lower case, a symbol, one number and the length of the password is between 6 and 16 char.

Firstly, we need to check if the password satisfies the password length requirement (used the len() for this). Next check if it has at least one symbol if the condition satisfies check if it has at least one lower case letter, one upper-case and at least one integer/number else prompt the user with appropriate error message at each failed condition and allow the user to enter the password again this can be achieved using a while loop. Loop till all the conditions in IF statement is satisfied. On success, prompt the user that the password has been saved.

The code sample is,

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/1_1.PNG)

### Output is:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/1_2.PNG)


## Requirement 2

To perform string formatting to get the middle word of a sentence, longest word and to reverse the sentence entered by the user.

Read the input from the user. Split each word using the split function and save the result into a list, which makes it easier to work with each word.
To get the middle word of the sentence, get the length of the list, if its even number print the elements that are at (list length)/2 and(list length/2)+1 position. If the length is an odd number just print the middle element.
Longest word in the sentence: Append the length of each word in one list to another list. Next get the index of highest number of the second list, and print the element present at that index from the first list.
Reverse sentence : As the last character in a string has an index of -1. If we use it as follows to reverse the entire sentence

Code sample:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/2_1.PNG)

### Output:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/2_2.PNG)

## Requirement 3

### To print all the triplets in the list which gives sum of 0

Code sample: 

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/3_1.PNG)

### Output

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/3_2.PNG)

## Requirement 4

### To print the list of students enrolled in both Python, Web Application courses and who are not common in both.

Firstly check if a student enrolled in Python is in Web App class, if yes print his name.
Next check if the student enrolled in Python is not present in Web App and print his name. Also check if he is enrolled in Wen and not in Python

Code sample: 


![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/4_1.PNG)

### Output

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/4_2.PNG)

## Requirement 5

### Python program which displays the Airline and Hotel booking id of a user for a departure date

Code sample:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/5_1.PNG)

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/5_2.PNG)

### Output
![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/5_3.PNG)

### Requirement 6

### To print the frequently occured number in a list
Here, a set of 15 random integers are generated and bincount().argmax() under numpy library is used to print out the number with maximum occurences

Code sample:

![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/6_1.PNG)

### Output
 
![](https://github.com/BhargaviSiddipeta/Python/blob/master/LAB/Lab_1/Documentation/6_2.PNG)


<a href="https://github.com/BhargaviSiddipeta/Python/tree/master/LAB/Lab_1/Source/Lab1_python">Source Code</a>




