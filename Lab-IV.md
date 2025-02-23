# Purpose 

The goal of this lab is to use the **Euler Method** to model system that are changing with time. The difference from the last lab is that we are changing both the horizontal and vertical components of the position, rather than just the vertical component of the ball. We are still going to be seeing how the system changes with time, through numerical calculations through tiny steps in time, just that now we are doing it both vertically and horizontally. 

# Projectile Motion 

Applying 2-D projectile motion with resistance in a recursive format looks like 

$$x[i] = x[i-1] + vx[i-1]*dt$$
$$vx[i] = vx[i-1] + ax(input \space parameters)*dt$$

$$y[i] = y[i-1] + vy[i-1]*dt$$
$$vy[i] = vy[i-1] + ay(input \space parameters)*dt$$

for positions (x,y) and velocities (vx,vy). The ax and ay represents functions that calculate the vertical and horizontal components of acceleration of this ball accounting for air resistance. Therefore, all the inital conditions that are needed for the Euler Method should be initialized like we did below: 

```python 
# enter the mass, radius of cannon ball
m =  10 # what is a good value for the mass of a cannon ball
r =  0.5#radius of cannon ball

# enter acceleration
g = -9.8

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0 * np.cos(theta0)
v0y = v0 * np.sin(theta0)

# enter time step dt
dt = 0.05
tmax = 1
```

# Acceleration with Air Resistance 

One of the crucial components that represents air resistance is the co-efficient of the drag force ($B_2$). This quantity is given by: 

$$B_2 = \frac{1}{2} C \rho A$$

where, 
* C = constant.  Set this equal to 0.5
* rho is the density of air.  We set this to 1.225 kg/m$^3$ for the density of air at sea level.
* A is the cross-sectional area of the cannonball. Before, in the previous code block we see that we have initialized the radius to be 0.5 m. Therefore, we can find out the cross-sectional area by $\pi r^2$. 
 
## Functions 

We need two *acceleration* functions to calculate each part of the acceleration felt by the cannonball. 

For the vertical acceleration function, we need a program should have the following: 

* Parameters
  * v = speed of object
  * vy = velocity of object in the y direction
  * m = mass of object
  * B2 = coefficient of quadratic drag term.  This should be an optional argument that has a default value of zero.

* Process
  * calculate the acceleration due to air resistance
  * You need to keep track of the direction of velocity and make sure the drag force is always opposite of velocity.  
  * We'll use the equation that was derived from Giordano and Nakanashi Equation 2.19: 
  $a_{drag, y} =  -\frac{B_2}{m} v ~v_y$
  * We'll need to add acceleration due to gravity to get the total acceleration, i.e. $a_y = g -\frac{B_2}{m} v ~v_y$
  
  where, $v$ is the speed or magnitude of the velocity, and $v_y$ is the velocity in the y direction.  
  
* Returned Values
  * ay = acceleration in the y direction

This function's code: 

```python
def a_y(v,vy,m,B2):
  '''
  Function that calculates vertical acceleration with air resistance

  Parameters:
    v: velocity of the projectile
    vy : vertical velocity of the projectile
    m: Mass of the projectile
    B2: Coefficient of Drag of the Projectile

  Returs:
    float: Vertical Acceleration(a_y)
  '''
  a = g - B2/m * v * vy
  return a
```

For the horizontal function, the inputs and outputs are the same just switched with horizontal components. But another thing to note is that there is no acceleration due to gravity as the only force affecting the cannonball in the horizontal direction is the drag force. Therefore, $a_{x} = -\frac{B_2}{m} v ~v_x$

This function's code: 

```python 
def a_x(v,vx,m,B2):
  '''
  Function that calculates horizontal acceleration with air resistance

  Parameters:
    v: velocity of the projectile
    vy : vertical velocity of the projectile
    m: Mass of the projectile
    B2: Coefficient of Drag of the Projectile

  Returs:
    float: Horizontal Acceleration(a_y)
  '''
  a = -B2/m * v * vx
  return a

```

Now we need a *calculate* function that calculates all the different quantities through the Euler Method. This functions needs to do following: 

  Parameterss:
    x: Initial x position
    y: Initial y position
    v_x: Initial x-component of velocity
    v_y: Initial y-component of velocity
    B2: Drag Coefficient
    dt: Timestep
  
* Process: 
  * It needs to take in all the initial conditions and initialize those values in proper arrays of time, positions and velocities
  * Then it needs to use the calculate the positions and velocities through the Euler Method

 
* Returned Value(s):
  * numpy.ndarray: x-position (x_arr)
  * numpy.ndarray: y-position (y_arr)
  * numpy.ndarray: x-velocity (vx)
  * numpy.ndarray: y-velocity (vy)
  * numpy.ndarray: time (t)

**Note:** One interesting to think about is how to select in a value of t as due to the inclusion of air resistance, we can't precisely calculate the time it falls to the ground. Therefore, the functions needs to determine the vertical height of each timestep and see if it reaches the ground (y=0). 

The calculate function: 

```python 
def calculate(x,y, v_x,v_y,B2, dt):
  '''
  Initalizes all the boundary conditions then calculates position, velocity of both
  x and y-components through the Euler Method

  Parameterss:
    x: Initial x position
    y: Initial y position
    v_x: Initial x-component of velocity
    v_y: Initial y-component of velocity
    B2: Drag Coefficient
    dt: Timestep

  Returns:
    numpy.ndarray: x-position (x_arr)
    numpy.ndarray: y-position (y_arr)
    numpy.ndarray: x-velocity (vx)
    numpy.ndarray: y-velocity (vy)
    numpy.ndarray: time (t)

  '''
  x_arr = [x]
  y_arr = [y]
  vx = [v_x]
  vy = [v_y]
  t = [0]
  i = 0

  while y_arr[i-1] >= 0:
    i = i + 1
    x_arr.append(x_arr[i-1] + vx[i-1]*dt)
    vx.append(vx[i-1] + a_x(np.sqrt(vx[i-1]**2 + vy[i-1]**2 ),vx[i-1],m,B2)*dt)

    y_arr.append(y_arr[i-1] + vy[i-1]*dt)
    vy.append(vy[i-1] + a_y(np.sqrt(vx[i-1]**2 + vy[i-1]**2),vy[i-1],m,B2)*dt)

    t.append(t[i-1] + dt)
  return x_arr,y_arr,vx,vy,t
```

## Plotting and Visualization

Therefore, using the function and calculating for the initial conditions we initialized before, we get the trajectory graph like the following graph: 


<p align="center">
  <img src="https://github.com/user-attachments/assets/0932c722-a0c1-4161-9ee1-f604e28fc009" />
</p>

which is very different from the parabolic path we see and are familiar with kinematics that ignores air resistance. 

Calling and Visualization Code: 

```python 
# Call your function to run the calculation
x,y,vx,vy,t = calculate(x0,y0,v0x,v0y,myB2,dt)
# plot your results
plt.title("Trajectory of Cannon ball with air resistance")
plt.plot(x,y, label = 'Trajectory')
plt.xlabel("Horizontal Distance(m)")
plt.ylabel("Vertical Distance(m)")
plt.legend()
plt.show()
```

## Exploring Range

After plotting the graph, we tested the same object but with 4 different angles to see how will it differ from each other and from trajectory without resistance. Here is the result:

<p align="center">
  <img src="https://github.com/user-attachments/assets/0fd57152-7779-48fc-853c-2651bbb521bd" />
</p>

Code: 

```python 
theta0_degs = np.arange(15,90,15)
for theta0_deg in theta0_degs:
  v0x = v0 * np.cos(np.radians(theta0_deg))
  v0y = v0 * np.sin(np.radians(theta0_deg))
  x,y,vx,vy,t = calculate(x0,y0,v0x,v0y,myB2,dt)
  plt.plot(x,y, label=f"{theta0_deg} degrees")
  plt.title("Different Trajectors with different angles")
  plt.xlabel("Horizontal Distance(m)")
  plt.ylabel("Vertical Distance(m)")
  plt.legend()
```

Where we can see some major differences. In the case of no air resistance, the best angle to launch the projectile like a cannonball was 45 degrees, while from this result, it shows that if air resistance takes into account, much lower angles have higher range than in 45 degrees. 