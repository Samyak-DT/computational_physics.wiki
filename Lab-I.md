# Purpose of the Lab: 

#### To revise and learn basic concepts about programming, conditionals, loops and plotting in Python

### Markdown

We learned about Markdown and how to format texts. Like if you want the letter to be **bold**, *italic*, or ***both*** and also learned some LATEX by putting in some kinematic formulas like 

```math 
y = y_0 = v_{iy} t + \frac{1}{2} a t ^ 2
```  
```math 
v_f = v_i + a t 
```  
### Formatted Printing 

We learned about the fact that in the
```python 
print(f"my ratio = {myratio:.2f}") #for limiting no of decimal places 
```

### Lists 
We learned about lists, how to index, how to append elements into lists and much more. 

```python 
fib = [1,2,3,5,8,13,21,34,55,84]
#Using Indexes
print(fib[7])
print(f"The no of entires in fib are {len(fib)}")
print(fib[5])
```

```python 
#Appending the List 
list=[]
list.append(16)
list.append(25)
list.append(121)
list.append(169)
list.append(225)
print(list)
```

### Loops 

We learned about the loops, the different ways to loop, and the two statments to use for loops 

```python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
x=0
while x <= 10:
  print(x)
  x += 2
```

```python
# Use a for loop to add up the multiples of 3 that are less than 100.
x=0
sum=0
while x<100:
  if x%3 == 0:
    sum+=x
    print(sum)
  x+=1
```

### Conditionals 
We learned about conditionals to test for true values and equal strings. 

 

```python 
# Test whether or not 18/2 is the same as 36/4
if 18/2 == 36/4: print("True")
else: print("False")
```

```python 
# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
i=0
if x == y: print("True")
else:
  for xx,yy in zip(x,y):
    i+=1
    if xx != yy:
      print(f"{xx} in x is different from {yy} in y on the {i} position")
```

### Functions 

We learned about functions, about what parameters and arguments are and how to use them and we wrote something down for some problems. 

```python
#Defining a Function and using it
def feet2miles(feet):
  return feet/5280

mymiles=feet2miles(myfeet)
print(mymiles)
```

### Plotting 

We learned about plotting figures and using subfigures by plotting kinematic equations of certain  situations and graphed those equations and some trigonometric equations as well. 

#### Trigonometric Graphs of $$sin(\theta)$$ and $$cos(\theta)$$ 

![image](https://github.com/user-attachments/assets/229e0d16-c291-4826-84ce-831803b214bb)


### Kinematics

#### Question About Kinematics: Suppose you are standing on a cliff 50 meters high. You throw a ball almost straight up with a velocity of 15 m/s. It misses the edge of the cliff on the way down so it will continue all the way to the ground below. Graph the height, velocity and acceleration function of ball from when it went up to when it lands down on the ground

Below are the graphs for the above problem

![image](https://github.com/user-attachments/assets/e6367875-9a73-4872-b784-510d5c25948f)

![image](https://github.com/user-attachments/assets/6f0f2890-e562-40b3-802c-b456ed008193)

![image](https://github.com/user-attachments/assets/a7457ea3-40da-4075-adcb-843609f44937)

All of the figures with the same x-axis

![image](https://github.com/user-attachments/assets/da6d899c-71e8-48e0-bc44-69341f1485c0)









