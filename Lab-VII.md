# Purpose 

**The purpose of this lab to learn about the various ways to implement numerical integration. We'll learn the trapezoid method of integration and use it for different type of functions, use Python in-built functions and the Monte Carlo way of solving integration. We'll also check the accuracy of different types of numerical integration.**

# Trapezoid Integration Method 

![image](https://github.com/user-attachments/assets/d519f33b-8277-42f0-8bee-94927fb13e68)

The first method we'll learn to do numerical integration is trapezoid method of integration. Like how where in integration, it was sum of a bunch of approximated small rectangles and as we decrease the width of the rectangles to zero. This method is the same but instead of taking rectangles, we're taking trapezoids in order to increase the accuracy. And since we're doing this numerically, the width cannot go to zero, but we can decrease it as much possible such that the numerical model lines up closely to real value. 

These numerical methods of integration might seem crude as there are analytical ways to calculate area under the functions, but these types of numerical integration becomes invaluable where there is no known analytic solutions. 

We know the area of the trapezoid is 

$$ \text{Area of Trapezoid} = 1/2 \times base \times (\text{sum of two parallel lines}) $$

In numerical integral this amounts to 

$$ Area = 1/2 \times dt * (\text{f(x) + f(x+1) })$$

This is the main formula which you use over small steps to get a accurate approximation of the integral . 

Therefore, a function that calculates the integral through this functions must need a array of x and y-values of the function with the same timestep difference, which then the function uses the above trapezoid area formula to loop over the values and get the area of the whole range provided by y and x-values.

Code: 

```python 
def trap(y,x):
  '''
  Description:
    Function that integrates a function with array y and x-values with the trapezoid
    values
  Parameters:
    y: Array of y-values of the function
    x: Array of x-values of the function
  Returns:
    integral: integral of the given values
  '''
  integral=0
  i=1
  while i <= len(y)-1:
    integral+= 1/2 * (x[i]-x[i-1]) * (y[i]+y[i-1])
    i+=1
  return integral
```

# Approximating Area under Different Curves

Now that we have a function that can approximate the area under the curve, let us put it to the test and see how it works and how accurate our functions in finding the area. 

## Calculating Area Under a Half Circle 

The first curve we'll test it against is a half circle. We first need to write a function that make a half circle function. Therefore, it accepts the range of x-values over the half circle and the radius of the circle it wants to make and then gives us the the function values of the circle (y-values). 

```python 
def mycircle(x, r=2):
  '''
  Description:
    Function that gives the y values of a the circle with a certain radius and x values
  Parameters:
    x: Array of x-values you want y-value of
    Optional:
      r: Raidus of the Circle. Default Value = 2
  Returns:
    y: Array of y-values
  '''
  y=np.sqrt(r**2-x**2)
  return y
```

Now we'll approximate the area under the half circle of radius 2. We'll generate 100 x-values between -2 and 2 and pass it through the above function so that we get the function values (y-values) of the half circle. Then we'll pass the x and y-values through our trapezoidal integration function to approximate the area of the function. From the code below, we get the value of the area as 6.27644. 

Code: 
```python 
x = np.linspace(-2,2,100)
y = mycircle(x)
Area=trap(y,x)
print(f"The area of this half circle is {Area:.5f}")
```

### Accuracy of the Integral 

We can easily determine the area under the circle through the formula $\frac{\pi r^2}{2}$. Putting the value of 2, gets us the area of $2 \pi$. If we compare to the result given by the trapezoidal function then divide by the true value and then multiply by 100, we can get the percent error of our function. 

```python 
aValue=np.pi * 2**2 /2
pError= np.abs(aValue - trap(y,x))/aValue * 100
print(pError)
```

It shows the value of 0.107 percent which is very close the actual value of the function. 

### Impact of Spacing in the x-array 

We want to see how the impact of spacing (width of the trapezoid) will affect the accuracy of the numerical integration. Therefore, we made a list of array between -2 and 2 but now we have 1000 values so the width of the trapezoid would 10 times smaller. And using the same code as above, we can see the percent error value as 0.00335 percent which is much smaller than 0.107 percent, showing that decreasing the width of the trapezoid does increase the accuracy of the function 

Code: 
```python 
x = np.linspace(-2,2,1000)
y = mycircle(x)
Area=trap(y,x)
print(f"The area of this half circle is {Area:.5f}")
aValue=np.pi * 2**2 /2
pError= np.abs(aValue - trap(y,x))/aValue * 100
print(pError)
```

## Integral of a Gaussian Distribution 

This is the second function we'll approximate the area under. Just like the half-circle, we first need a function that takes in some initial parameters (in the case of the Gaussian distribution it is the bunch of values distributed, its mean and its standard deviation) and then gives us function values(y-values) of the Gaussian distribution. 

Code: 

```python 
def mygauss(x,mean,sigma):
  '''
  Description
    Function that gives Gaussian probability values according to x-values, mean
    and std dev
  Parameters:
    x: Array of x-values
    mean: Mean of x-values
    sigma: Standard Deviation of the Distribution
  Returns:
    fx: Array of values of the Gaussian Function
  '''
  i = 1
  Area=0
  A = 1/(sigma * np.sqrt(2*np.pi))
  B = np.exp(-(x - mean)**2 / (2 * sigma**2 ))
  fx = A * B
  return fx
```
### Accuracy 

Just like before, we'll try the accuracy of the trapezoid function for a bunch of points. For this we did 100 values for three different ranges, from -3, -2 or -1 standard deviation to 1, 2, 3 standard deviation respectively. Then using [Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution), we got the accurate results for all of these ranges and then compared it to the results gotten by the trapezoidal integration function to get the percentage difference 

Code:  

```python 
sigma=1
mean=0
#-sigma to sigma 
x=np.linspace(-sigma,sigma,100)
y=mygauss(x, mean, sigma)
result1=trap(y,x)
eValue=0.682689492137
pError= np.abs(eValue - result1)/eValue * 100
print(f"The percent error is {pError} %")
print(f"The Area under the Gaussian is {result1:.5f}")
```

Percent Error: 0.00214 %

```python 
# -2 sigma to 2 sigma 
x=np.linspace(-2* sigma,2 * sigma,100)
y=mygauss(x, mean, sigma)
result=trap(y,x)
eValue=0.954499736104
pError= np.abs(eValue - result)/eValue * 100
print(f"The percent error is {pError} %")
print(f"The Area under the Gaussian is {result:.5f}")
```

Percent Error: 0.00308 % 

```python 
# -3 sigma to 3 sigma 
x=np.linspace(-3* sigma,3 * sigma,100)
y=mygauss(x, mean, sigma)
result=trap(y,x)
eValue=0.997300203937
pError= np.abs(eValue - result)/eValue * 100
print(f"The percent error is {pError} %")
print(f"The Area under the Gaussian is {result:.5f}")
```

Percent Error: 0.000816% 

As you can see, the value 

# Python Built-In Functions 

Python also has built-in function that can numerically integrate and find area under a curve. We can the SciPy library to get  ```scipy.integrate.trapezoid``` that does the trapezoidal integration method like our function. We can use this to approximate the half-circle and the Gaussian Distribution like we did above. 

Code: 
```python 
# import scipy.integrate.trapezoid
import scipy.integrate
# set up x and y arrays for the half circle
x = np.linspace(-2,2,1000)
y = mycircle(x)
# call scipy.integrate.trapezoid to perform the integration
intAnswer=scipy.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
print(f"Expected Answer: {intAnswer}, Numerical Integrated Answer: {Area}")
```

```python 
# set up x and y arrays for the gaussian
x = np.linspace(-sigma, sigma,1000)
mean = 0
sigma = 1
y = mygauss(x, mean, sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
intAnswer=scipy.integrate.trapezoid(y,x)
# print your result and the expected answer in a formatted print statement
print(f"Expected Answer: {intAnswer}, Numerical Integrated Answer: {result1}")
```

# Calculating Area Using Monte Carlo  

There is also another way to do numerical integration using Monte Carlo simulations. In this method, you can a square/rectangle that encompasses the entire curve with some space. We can easily find the area of this square/rectangle. Then you randomly send random points into that area and check if the point falls under the point or not. You keep track of the amount of the points you send and the amount of points that falls under the curve. Then after a lot of random points shot in this area, we should have the entire area covered in points. Then you take the no of points inside the curve, divide it by the total points you shot in the area and multiply by the area of the square and the rectangle. 

Therefore, we need a function that does the above thing for the half circle formula: 

Code: 
```python 
def mcintegrate(r,visualize=True):
  '''
  Description:
    Function that calculates the area under the half-hemispheres using Monte Carlo
    simulation and can plot the results if prompted
  Parameters:
    r: Radius of the circle
    Optional:
      visualize: Boolen to visualize the results or not. Default Value = True.
  Returns:
    Area: Area under the half-hemisphere
  '''
  x = np.random.uniform(-r,r,10000)
  y = np.random.uniform(0,r,10000)
  f_x = np.linspace(-r,r,1000)
  f_y = np.sqrt(r**2 - f_x**2)
  inside=0
  Area=0
  for i in range(len(x)-1):
    if y[i] <= np.sqrt(r**2-x[i]**2):
      inside+=1
      if visualize:
        plt.plot(x[i],y[i], "bo")
    else:
      if visualize:
        plt.plot(x[i],y[i],"ro")
  Area = inside/len(x) * (2 * r **2)
  plt.plot(f_x,f_y, 'k-', label="Function")
  plt.title(f"Graph of Circle whose Area is {Area}")
  plt.xlabel("x")
  plt.ylabel("y")
  plt.legend()
  return Area
```

Using it on the half circle with radius 2, will give us the following graph. 

![image](https://github.com/user-attachments/assets/0f0463c0-1239-4c9f-b295-3450ea0d9b39)
