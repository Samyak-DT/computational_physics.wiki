# Purpose: 

**The purpose of this lab is to use the Euler-Cromer Method to simulate the simple harmonic motion and add other forces to simulate more realistic version of the simple harmonic oscillator.**

# Visualize Data and Solution for Simple Harmonic Oscillator 

We import our modules and then we import some data from the simple harmonic oscillators and then we display the position vs time graph of the SHO. 

![image](https://github.com/user-attachments/assets/dd753224-a583-4774-9081-be95c14deef6)

Then we define a function `shm` which plots the position through the analytic solution of a SHO, given below. Using it and manipulating the values of A and $\omega$, we estimate the amplitude to be 0.044m and the time period to be 0.75 s. Using that in the formula $\omega = \frac{2 \pi}{T}$, we get omega as $\approx$ 8.38 rad/s. 

```python
def shm(A, omega,phi,t):
  '''
  Function that finds the analytic solution for SHO

  Parameters:
    A: Amplitude of the SHM
    omega: Angular Velocity
    phi: Phase Constant
    t: Time Period

  Returned Value(s):
    pos: Position of the SHO
  '''
  pos = A * np.cos(omega*t - phi)
  return pos
```

Using the above values to plot the analytic solution of SHO mathces pretty closely to the data of the SHO we have. 

![image](https://github.com/user-attachments/assets/70720967-0d2c-4d6b-bd21-42c0fd5225f2)

Code: 

```python 
t = np.linspace(0,np.max(time),1000)
m=113
phi=-0.7
T = 0.75
omega = 2 * np.pi / T

plt.figure(figsize=(8,6))
plt.plot(time,position,'bo', label="Real Data")
plt.plot(t,shm(A,omega,phi,t),'k--', label="Analytic Solution")
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.title("Analytic Solution of Mass on a Spring")
plt.ylim(-0.045,0.06)
plt.legend()
```

From the above, taking the above data, we get initial position as 0.029m, initial velocity is -0.322 m/s, the angular velocity is 8.38 rad/s and the spring constant is 10.53 and mass as 0.15 kg. 

We'll use these initial conditions in the following models in order to simulate SHO with first the Euler Method and then the Euler-Cromer Method. 

# Model Motion with the Euler Method 

In order to model this simple harmonic motion with the Euler Method, we'll need a bunch of functions for the main program to call. 

## Coding Functions

First, we need a ***acceleration*** function that does the following: 
* Input
  * spring constant, $k$
  * mass, $m$
  * displacement from equilibrium, $x$

* The function should calculate the acceleration using Hooke's law.  Make sure you correctly account for the direction of the force!

* The function should return acceleration

Code: 

```python 
def acceleration(k,m,x):
  """
  Description: Finds the acceleration of mass on spring using Hooke's Law
  Parameters:
    k: Spring Constant
    m: Mass of the Object
    x: Displacement from the Equilibrium
  Returned Value(s):
    a: Acceleration
  """
  # your code here
  a = - (k/m) * x
  return a
```

Then we'll need an ***initialization*** function that does the following: 
* Input
  * initial position, $x_0$
  * initial velocity, $v_0$
  * total time, $tmax$
  * time step, $dt$

* The function should:
  *  calculate the number of time steps
  ```
  nsteps = int(tmax/dt)
  ```
  * create the time, position and velocity arrays using `np.zeros`
  * set the first value of the position array to $x_0$
  * set the first value of the velocity array to $v_0$

* The function should return
  * time array
  * position array
  * velocity array

Code: 

```python 
def initialize(x0,v0,tmax,dt):
  """
  Description:
  Function that initializes the inital conditions into correct data formats
  Parameters:
    x0: Initial Position
    v0: Initial Velocity
    tmax: Total Time
    dt: Timestep

  Returned Value(s):
    x: Position Array
    v: Velocity Array
    t: Time Array
  """
  nsteps = int(tmax/dt)
  x = np.zeros(nsteps)
  v = np.zeros(nsteps)
  t = np.zeros(nsteps)
  x[0]=x0
  v[0]=v0
  return x,v,t
```

We also need a ***calculation*** function that does the following: 
* Input
  * time array
  * position array
  * velocity array
  * spring constant, $k$
  * mass, $m$
  * time step, dt

* The function should calculate the position and velocity as a function of time using the Euler method.

* Return
  * time array
  * position array
  * velocity array

Code: 

```python 
def calculate(x,v,t,m,k,dt):
  """
  Description:
  Function that calculates the position and velocities through the Euler method

  Parameters:
    x: Position Array from initialize()
    v: Velocity Array from initialize()
    t: Time Array from initialize()
    m: Mass of the object
    k: Spring Constant
    dt: Timestep

  Returned Value(s):
    x: Position Array with the Calculated Values
    v: Velocity Array with the Calculated Values
    t: Time Array
  """

  # your code here
  for i in range(1,len(t)):
    x[i]=x[i-1] + v[i-1]*dt
    v[i]=v[i-1] + acceleration(k,0.150,x[i-1])*dt
    t[i] = t[i-1] + dt
  return x,v,t
```

Then we wrote a main program where we put all the initial conditions and then plotted the numerical solution through Euler's method with the analytic solution for the SHO. As we can see below, there is a stark difference between the numerical model we built and the analytic solution we have from before with the numerical model 

![image](https://github.com/user-attachments/assets/f17d96bc-77a7-4fa2-bafb-e6e8f3c2f472)

Code: 

```python 
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = position[0]
vx0 = velocity[0]

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150
k = k

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*0.75


# call initialize
x,v,t=initialize(x0,vx0,tmax,dt)


# call calculate
pos,vel,time=calculate(x,v,t,m,k,dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time,pos,'k--',label="Euler Method Approximation")
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.grid(True)
plt.title("Euler Method vs Analytical Solution for Simple Harmonic Motion")

# overplot your analytic solution from Part 1
plt.plot(t,shm(A,omega,phi,t),'b-', label= "Analytic Solution")
plt.legend()
```

The above discrepancy is due to instability of the Euler Method. While it may have been negligible in the earlier methods, in simple harmonic and oscillatory motion, the instability of the model shows with the discrepancy getting with as time increases. It might be obvious to people that the next step is to take a smaller timestep. And while that does help with the discrepancy, it still rises as time goes on. Therefore, in order to understand discrepancy we need to look at the conservation of energy in this system.

## Conservation of Energy

The total mechanical energy of a mass oscillating on a spring is:

$$ E = KE + PE  $$

For a one-dimensional oscillator that is moving only in the x direction, the total energy is:

$$ E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2 $$

Plotting this into a energy vs time graph gives us the following graph. And there is where the problem lies. In any closed system, the total energy should remain same. But in this model we built with the Euler method, the total energy is increasing with time. Therefore, that discrepancy of increased energy shows up as discrepancy in increasing amplitude in the motion of the SHO. 

![image](https://github.com/user-attachments/assets/e84f88b1-0af8-4e60-baa0-ebbb33caafbc)

Code: 

```python 
# Your plot of energy vs time here
E = 0.5 * m * v**2 + 0.5 * k * x**2
plt.plot(time,E)
plt.title("Energy Level for Euler Method Approximation of SHM")
plt.xlabel("Time(s)")
plt.ylabel("Energy(J)")
```

Now we'll look at a slight change in Euler's Method that help us solve this discrepancy called the Euler-Cromer Method. 

# Model Motion with the Euler-Cromer Method

The Euler-Cromer Method is very similar to the Euler Method. But the crucial difference, in this case is rather than using the previous timestep's velocity to calculate the this timesteps' position, we first calculate this timestep velocity and use the current timestep velocity to calculate the current timestep position. 

Therefore, we'll need a modified ***calculation*** function, where 

* the inputs and outputs remain same

* Modified Process: 
  * you calculate $v_{i}$ before  $x_{i}$
  * you use $v_{i}$ instead of $v_{i-1}$ when calculating $x_{i}$.

Code: 

```python 
def euler_cromer_calculate(x,v,t,m,k,dt):
  """
  Description:
    Function that Calculates the Position and Velocities through Euler-Cromer Method

  Parameters:
    x: Position Array from initialize()
    v: Velocity Array from initialize()
    t: Time Array from initialize()
    m: Mass of the Object
    k: Spring Constant
    dt: Timestep

  Returned Value(s):
    x: Array of Calculated Position Values
    v: Array of Calculated Velocity Values
    t: Time Array
  """
  for i in range(1,len(t)):
    v[i]=v[i-1] + acceleration(k,0.150,x[i-1])*dt
    x[i]=x[i-1] + v[i]*dt
    t[i] = t[i-1] + dt
  return x,v,t
```

Plotting this, we can still see some discrepancy but it's much closer and the amplitude doesn't increase with time. 

![image](https://github.com/user-attachments/assets/fc195f06-fd4f-4b43-adbd-7d4572292917)

Code: 
```python 
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate

x,v,t=initialize(x0,vx0,tmax,dt)
pos,vel,time=euler_cromer_calculate(x,v,t,m,k,dt)
plt.figure(figsize=(8,6))
plt.plot(time,pos, "--", label="Euler-Cromer Method")
plt.grid(True)
plt.plot(t,shm(A,omega,phi,t),label='Analytical Solution')
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.title("Euler-Cromer Method vs Analytical Solution of Simple Harmonic Motion")
plt.legend()
```

## Conservation of Energy 

As we can see, the energy is much more stable and constant in time, than the Euler method. 

![image](https://github.com/user-attachments/assets/bbb7a2e7-2632-4c2b-93a0-7398c6ad4255)

Code: 

```python 
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here
E = 0.5 * m * v**2 + 0.5 * k * x**2
plt.plot(time,E)
plt.ylim(0,0.05)
plt.title("Energy Level for Euler-Cromer Method Approximation of SHM")
plt.xlabel("Time(s)")
plt.ylabel("Energy(J)")
```

# Euler-Cromer for more Realistic Motion of Spring and Pendulum 

## Euler-Cromer Method for Simple Harmonic Oscillator with Damping 

## Damped and Driven Mass on a Spring 

## Damped and Driven Pendulum 

