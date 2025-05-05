# Purpose 

**The purpose of the lab is to simulate random walk in both one and two dimensions and then simulating Brownian motion and then animating the Brownian motion.**

# Background 

The random walk or sometimes called a drunkard's walk is a random process of a path that is chosen by an object through consecutive steps in random steps on some space. While one might think since the steps can be completely random in any direction that in the long-term the mean distance in the random walk is zero but as we'll see it's not zero and is dependent on step size on the random walk.  

# Random Walkers in One Dimension 

## Randomwalker Function 

Let us model a random walker in one dimension. That means the random walk can happen only in one way. In our place let's say up and down. We created a function `randomwalker` which simulates this. In order to simluate random behavior in Python, we can use `np.random.random` function in `numpy` library to have a random number be chosen between 0 and 1. Therefore, if we make a conditional at 0.5 or the midpoint of 0 and 1, we can simulate random walk of going up and down. To the function, we need the input of no of steps and the stepsize of the random walk and we get the output of array of the position of the random walk of the object. 

Code: 

```python 
# Your randomwalker function here
def randomwalker(Nsteps=100,stepsize=1):
''' 
  Description: Function that simulates random walk in one dimension 
  Parameters: 
    Nsteps [Optional]: No of steps in the random walk simulation. Default Value = 100
    stepsize [Optional]: Stepsize of the random walk simulation. Default Value = 1
  Returned Value:
    x: the position array
'''
  x=np.zeros(Nsteps)
  for i in range(Nsteps):
    q =  np.random.random()
    if  q < 0.5:
      x[i]=x[i-1]-stepsize
    else:
      x[i]=x[i-1]+stepsize
  return x
```

## Two Randomwalker Function 

Now that we have a `randomwalker` function, let's us simulate two walkers using this function. As we see in the graph below, after 100 steps taken randomly up or down that the two random walkers end up in different positions at the end of the 100 steps going up or down. One thing to note is that these two random walkers are only moving in one direction: up or down. The x-axis is just the steps and technically, the two walkers are on axis and their final position is just position on that one-axis (in this case 2 and - 16 for the ones below). 



## The Mean-Square Distance 

## Relationship between the step size and best-fit slope

# Random Walk in 2D 

# Brownian Motion 

# Animating the Brownian Motion 