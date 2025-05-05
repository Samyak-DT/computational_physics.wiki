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

Now that we have a `randomwalker` function, let's us simulate two walkers using this function. As we see in the graph below, after 100 steps taken randomly up or down that the two random walkers end up in different positions at the end of the 100 steps going up or down. One thing to note is that these two random walkers are only moving in one direction: up or down. The x-axis is just the steps and technically, the two walkers are on axis and their final position is just position on that one-axis (in this case 0 and - 16 for the ones below). 

<p align="center">
<img src="https://github.com/user-attachments/assets/186ce0b0-fed0-4bae-9d9b-421d7c4966b3">
<br></br>
Graph of Two Random Walkers
</p> 

Code: 
```python 
# your code and graph here
x1=randomwalker()
x2=randomwalker()
t=np.linspace(0,len(x1),len(x1))
plt.scatter(t,x1,marker="*",color="b")
plt.scatter(t,x2,marker=".",color="k")
print(x1[-1],x2[-1])
plt.xlabel("Steps")
plt.ylabel("Position")
```
## The Mean-Square Distance 

Now we'll try to get the average of the square of the distance $\langle x^2 \rangle$ as a function of step number. First we'll make a loop for simulating 500 walkers where each walker will take 100 steps which we will cumulatively add and then divide by no of walkers (500). After that we'll plot to see the  relationship between mean square distance and the stepsize. When we try to best-fit line, we can see the relationship between the stepsize and the slope. From the graph below, we can see that the slope is 1.05.  

<p align="center">
<img src="https://github.com/user-attachments/assets/d3364463-fd76-40b9-99c8-b4e3403c4462">
<br></br>
Mean Square Position of an Object with stepsize of one
</p>

Code: 
```python 
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum=np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(Nwalkers):
  temp=randomwalker(Nsteps,stepsize=1)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum += temp**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
print(f"The mean square distance of walkers is {xsq_sum/Nwalkers}")

# create a plot of xsq_ave versus the number of steps.
a=np.arange(1,101)
plt.plot(a,xsq_sum/Nwalkers)


# fit a polynomial to your data 
c=np.polyfit(a,xsq_sum/Nwalkers,1)
xline=np.linspace(min(a),max(a),1000)
yline=np.polyval(c,xline)
print(c)

# plot the best-fit polynomial with the data
plt.plot(xline,yline,"--")
plt.xlabel("Steps")
plt.ylabel("Mean Square Position")
```

## Relationship between the step size and best-fit slope

Now let's us differ the stepsize into 2, 3 and 4 and then run the above program below. I have tabulated the values below. Looking at the table below, we can see that mean square distance is proportional the square of the stepsize. And the mean square distance is scales linearly with time. Now let's us  get into simulating Random Walk in 2D. 

| Step Size | Slope |
|----|----|
| 1| 1.05 |
| 2| 4.05|
| 3| 8.81|
| 4| 16.21|

# Random Walk in 2D 

People might think that random walk in 2D is simple extension of random walk in 1D. Just add another variables that represents another axis. But that would make it so that the random walk can only move in those two axis than any random direction in the two axes. The parameters and returned values haven't changed. The function `randomwalker2d` needs the no of steps in the randomwalk and its stepsize and now gives output of two arrays in x and y-direction. The main difference in the function from the earlier one is to ensure pure randomness in the direction it goes in 2D space. As you'll see, the result of this random walk is much more random and more flowing than the graph we saw earlier where the object just went "up" and "down" through the steps. 

<p align="center">
<img src="https://github.com/user-attachments/assets/6f2caceb-f977-4121-979e-2323abcfc5c7">
<br></br>
Random Walk in 2D
</p>

Code: 
```python 
# write a function randomwalker2d here
def randomwalker2d(Nsteps=100,stepsize=1):
'''
  Description: Simulated a Random Walk in 2D 
  Parameters:
    Nsteps [Optional]: No of steps in the random walk simulation. Default Value = 100
    stepsize [Optional]: Stepsize of the random walk simulation. Default Value = 1
  Returned Values: 
    x: x-position array of a random walk 
    y: y-position array of a random walk 
'''
  x=np.zeros(Nsteps)
  y=np.zeros(Nsteps)
  for i in range(Nsteps):
    q =  np.random.random()
    theta=np.random.random() * 2 * np.pi
    if  q < 0.5:
      x[i]=x[i-1]+stepsize*np.cos(theta)
      y[i]=y[i-1]-stepsize*np.sin(theta)
    else:
      x[i]=x[i-1]-stepsize*np.cos(theta)
      y[i]=y[i-1]+stepsize*np.sin(theta)
  return x,y

# create a test for your randomwalker2d function and plot the resulting (x,y) positions
t=np.linspace(0,len(x1),len(x1))
x,y=randomwalker2d(1000)
plt.scatter(x,y)
```

Now just like in the 1D version, we'll look at the differences in mean square distance $\langle x^2 \rangle$. This time we'll use a modified version of the code in order to account for the two position variables and to make a graph to compare it side by side. We have also tabulated the slope values in respect to timestep below

<p align="center">
<img src="https://github.com/user-attachments/assets/bc42adcc-138f-439d-b6b5-6860c80d3473">
<br></br>
Mean Square Distance with different stepsizes
</p>

| Step Size | Slope |
|----|----|
| 1| 0.98 |
| 2| 4.70|
| 3| 14.30|
| 4| 30.42|

Code: 

```python 
# determine how <r^2> scales with the number of steps, as we did in Part 1
stepsizes=[1,2,3,4]
Nwalkers=500
Nsteps=1000
rsq_sum=np.zeros(Nsteps)
for size in stepsizes:
  for i in range(Nwalkers):
    x, y = randomwalker2d(Nsteps, stepsize=size)
    rsq_sum += x**2 + y**2
  #print(f"The root mean square speed of walkers is {rsq_sum/Nwalkers}")
  a = np.arange(1,1001)
  plt.plot(a,rsq_sum/Nwalkers,label=f"stepsize={size}")
  c = np.polyfit(a,rsq_sum/Nwalkers,1)
  print(c)
  xline-np.linspace(1,1000,1000)
  yline=np.polyval(c,xline)

  plt.plot(xline,yline,"--")
  plt.legend()
```
# Brownian Motion 

Brownian Motion was a mysterious type of motion that was discovered by Robert Brown when looking at image of pollen through a microscope. The pollen moved erratically without any purpose or form. At first, Robert though it was due to magnetic that the pollen was affected but other non-magnetic materials also behaved in the same way. Later, Albert Einstein posited that this was due to the pollen being constantly struck by water molecules that we couldn't see but we could see its effects on the pollen. 

There is nothing much different in simulating Brownian Motion except the fact that we need to put limits on where the object could go. Essentially we're confining the random walk to a certain rectangular size. In addition to the number of steps and the stepsize like the last two function, we also now need a length function to know how big of square box do we constrain the Brownian motion in. As we'll see trying out for 100 steps and 1000 steps in the same 10x10 square box, you can see how much more Brownian interactions you can see inside the constrained space. 

<p align="center">
<img src="https://github.com/user-attachments/assets/f42fed28-a882-4587-b192-1bc74e9e6d70">
<br></br>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/bdadca33-567e-4f26-bdcc-584e08f69c02">
<br></br>
</p>

Code:
```python 
def brownian(Nsteps, stepsize=1,L=10):
'''
  Description: Function that simulates Brownian Motion in constrained space
  Parameters:
    Nsteps [Optional]: No of steps in the random walk simulation. Default Value = 100
    stepsize [Optional]: Stepsize of the random walk simulation. Default Value = 1
    L [Optional]: Length of the constrained square for the random walk. Default Value = 10
  Returned Value(s):
    x: array of x-position in random walk 
    y: array of y-position in random walk    
'''
    x = [5.0]
    y = [5.0]

    for i in range(Nsteps):
        angle = np.random.uniform(0, 2 * np.pi)
        dx = stepsize * np.cos(angle)
        dy = stepsize * np.sin(angle)
        new_x = x[-1] + dx
        new_y = y[-1] + dy
        if 0 < new_x < L and 0 < new_y < L:
            x.append(new_x)
            y.append(new_y)
    return np.array(x), np.array(y)

# plot the (x,y) position of the particle using 100 steps
x, y = brownian(100)
plt.plot(x,y,"b*")
plt.xlabel("x")
plt.ylabel("y")
plt.title("Brownian Motion with 100 steps")

# plot the (x,y) position of the particle using 1000 steps
x, y = brownian(1000)
plt.plot(x,y,"b*")
plt.xlabel("x")
plt.ylabel("y")
plt.title("Brownian Motion with 1000 steps")
```

## Animating the Brownian Motion 

Now we're going to animate the motion of particle in the gas. We'll need some relevant libraries in Python in order to make this work so we need to import those into the coding workspace. 

```python 
from matplotlib.animation import FuncAnimation
from matplotlib import rc
```

In addition to just running the animation, we'll also add a trail to show the complete trajectory of the random object. As we can see below, we can see the random nature of the walk in the animation shown below. 

https://github.com/user-attachments/assets/abae8551-bccb-4432-9738-853ea69593ce

Code: 

```python 
# ANIMATION CODE
# number of steps of random walker
nsteps = 10
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian(nsteps,L=L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)
line, = ax.plot([],[],'b-',linewidth=2)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point, line

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = [xrand[i]]
    ypos = [yrand[i]]
    point.set_data(xpos, ypos)
    line.set_data(xrand[:i+1],yrand[:i+1])
    return point, line

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()

# Run the animation here
rc('animation', html='jshtml')
anim_walker
```


