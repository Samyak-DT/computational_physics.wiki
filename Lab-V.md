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

As we can see, the energy is much more stable and constant in time, than the Euler method, making this a more accurate model for oscillatory motion.  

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

Therefore, we found out that Euler-Cromer method is a much better method to simulate oscillatory motion than the original Euler Method. But till now, we have been just modeling ideal simple harmonic motion. In order to create a more realistic model of a real-life simple harmonic oscillator, we need to add in the following factors into our model. 

## Friction/Damping of the Simple Harmonic Oscillator 

For a simple harmonic oscillator, the equation for a mass on a spring with a damping force is: 

$$ a_x = \omega^2  x - q v_x $$

where $\omega^2=\frac{k}{m}$ 

## Driving External Force on the Simple Harmonic Oscillator 

Adding a driving force in addition to the damping force will make the acceleration equation becomes 

$$a_x = - \omega^2 x - q v_x + F_D sin(\Omega_D t)$$

For this more realistic we can use the same [***initialization***](#Coding-Functions) functions we used earlier. But we'll need a new ***acceleration*** and ***calculate*** functions in order to account for the new parameters. 

Therefore, the new ***acceleration function*** takes in a lot more optional parameters according to what the user wants to model. Therefore, if the user wants to just model a simple harmonic it can just input the needed parameters to model a ideal simple harmonic oscillator. This means they can model a ideal simple harmonic oscillator, SHO with just damping, SHO with just driven force, and SHO with both damping and driven force. 

Code: 

```python 
def acceleration(omega, x, q=0, vx=0,FD=0,omegaD=0,t=0):
  """
  description:
    Program that does the acceleration with friction if provided the parameters
  parameters:
    angular frequency, $\omega$ (`omega`)
    displacement from equilibrium, $x$
    damping parameter, $q$
     - make this an optional input with a default value of zero.
    velocity in the x direction, $v_x$
     - make this an optional input with a default value of zero.
  return:
    acceleration
  """
  # your code here
  a = -omega**2 * x - q * vx + FD*np.sin(omegaD*t)
  return a
```

Just like the above function, the ***calculate*** function needs to also take in those same optional parameters from the user as this functions calls on the acceleration function and therefore needs to be able to give those values in order for the model to run properly.

Code: 

```python 
def calculate(x,v,t,omega,dt,q_in=0,FD_in=0,omegaD_in=0):
  """
  description: calculates the positon and velocity as a function of time using the Euler method
  parameters:
    time array
    position array
    velocity array
    angular frequency, $omega$
    time step, dt
    optional parameter (damping), $q=0$
  return:
    position array
    velocity array
    time array
  """
  # your code here
  for i in range(1,len(t)):
    #if i < 2:
      #print(FD_in)
    v[i]=v[i-1] + acceleration(omega,x[i-1],q=q_in,vx=v[i-1],FD=FD_in,omegaD=omegaD_in,t=t[i-1])*dt
    x[i]=x[i-1] + v[i]*dt
    t[i] = t[i-1] + dt
  return x,v,t
```

We used these function in order to a few different scenarios. 

### SHO With Damping

We chose 0,0.5,2.0,5.0 as values for the coefficient of damping and modeled a SHO with just damping in order to see its position vs time and the phase space(velocity vs position)

![image](https://github.com/user-attachments/assets/477d906c-d7d3-44ed-91ce-bbc6bc2d118c)

As we can see in the image, as the the coefficient of friction increase, the faster it comes to a stop, but while in the phase space, q=5 (red) seems to rest much faster q=2(green), if you look at position vs time q=2(green) comes to rest much faster meaning q=5(red) is overdamped. 

Code: 

```python 
A = .05
m = 1
k = 1
x0 = A
vx0 = 0
phi = 0
# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 3x the period
tmax = 3*T

# create figure and set the figure size to (10,4)
plt.figure(figsize=(10,4))

# adjust spacing between subplots
plt.subplots_adjust(wspace=.3)


# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
for myq in qvals:
  # call initialize
  pos_damp , vel_damp, t_damp = initialize(x0,vx0,tmax,dt)


  # call calculate
  pos_damp_out,vel_damp_out,t_damp=calculate(pos_damp,vel_damp,t_damp,omega,dt,q_in=myq)


  plt.subplot(1,2,1)
  # plot position versus time
  plt.plot(t_damp,pos_damp_out, label=f"q = {myq}")

  plt.subplot(1,2,2)
  # plot velocity vs position - the phase space diagram
  plt.plot(pos_damp_out,vel_damp_out, label=f"q = {myq}")

plt.subplot(1,2,1)
# overplot your analytic solution from Part 1
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=3,label='Analytic Solution')


# label axes for subplot(1,2,1) using 16 point font
plt.xlabel("Time(sec)", fontsize=16)
plt.ylabel("Position(m)",fontsize=16)
# add a title and legend for suplot(1,2,1)
plt.title("Different damping for SHM")
plt.legend()
plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel("Position(m)",fontsize=16)
plt.ylabel("Velocity(m/s)",fontsize=16)
# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title("Phase Space Diagram for SHM")
plt.legend()
```
### SHO with Damping and Driven 

Now we kept both damping and an external damping force. We kept the Coefficient of friction as 0.5 for all models while we varied the damping force with 0,0.5 and 1.2 as the values. As we can see, this external driving force really causes chaotic motion to appear in our systems to appear especially when FD=1.2

![image](https://github.com/user-attachments/assets/2873fa62-7546-405b-9dd5-c89d476593b9)

Code: 

```python 
A = .05
m = 1
k = 1
# set the initial conditions to easy values
x0 = A
vx0 = 0
phi = 0

# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi /omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 15x the period
tmax = 15*T

# add a figure with a figsize = (10,4)
plt.figure(figsize=(10,4))
# adjust the spacing between plots
plt.subplots_adjust(wspace=.3)

# use q = 0.5 while we vary the values of FD
myq = 0.5

# set the frequency of the damping force, OmegaD, to 1/3 of the
# natural frequency omega
OmegaD = 1/3*omega

# create a list of values to loop over
FDlist = [0, 0.5, 1.2]
for FD in FDlist:
  # call initialize and save returned arrays as t, x, and v
  x_in, v_in, t_in = initialize(x0,vx0,tmax,dt)

  # call calculate
  x,v,t=calculate(x_in,v_in,t_in,omega,dt,q_in=myq,FD_in=FD, omegaD_in=OmegaD)


  plt.subplot(1,2, 1)
  # plot position versus time, label each plot with value of q and FD
  plt.plot(t,x,label=f"q={myq}, FD={FD}")


  plt.subplot(1,2,2)
  # plot velocity vs position to create a phase-space diagram
  plt.plot(x,v,label=f"q={myq}, FD={FD}")
  # label each plot with value of q and FD




# overplot your analytic solution from Part 1
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = 0.05*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=1,label='Analytic Solution')

# add legend, labels and title for the left plot
plt.title("SHO with Damping")
plt.xlabel("Time(sec)")
plt.ylabel("Position(m)")
plt.legend()

plt.subplot(1,2,2)
# add legend, labels and title for the right plot
plt.title("Phase Space")
plt.xlabel("Position(m)")
plt.ylabel("Velocity(m/s)")
plt.legend()
```
## Euler-Cromer Method for Damped and Driven Pendulum 

We need to change the functions around for a pendulum as the equations differ from SHO to pendulum. SHO while simple harmonic was linear while pendulum is more circular, therefore, we need to deal with the angles. 

The acceleration for a  ideal simple pendulum is 

$$ \frac{d^2 \theta}{d t^2} = - \frac{g}{L} sin(\theta)$$

where $\omega^2 = \frac{g}{L}$ 

Therefore, keeping in the above factors would make it the acceleration of the pendulum as the following 

$$ a_{\theta} = - \omega^2 sin(\theta) - q v_x + F_D sin(\Omega_D t)$$

Therefore, seeing the changes the new ***acceleration function*** will need to have omega and vx as new parameters and change the formula to calculate the calculation 

```python 
def accelerationP(omega, x, q=0,vx=0,FD=0,OmegaD=0,t=0):
  """
  description:
    Finds the acceleration of the pendulum with firction and driving force if
    certain parameters are provided
  parameters:
    omega: angular velocity
    theta: angle of the pendulum
  optional:
    q: Coefficient of Friction. Default Value = 0
    F_D: Driving Force. Default Value = 0
    omega_t: External Angular Velocity. Default Value = 0
    t: Time-Array, Default Value = 0
  return:
    a: Acceleration
  """
  # your code here
  g = 9.8
  ax = -omega**2*np.sin(x) - q*vx + FD* np.sin(OmegaD*t)
  return ax
```

Other than needing the same changes as above, there's also changes as seeing chaotic motion, we need to account for the fact that the pendulum can go over therefore, we need to subtract or add $2 \pi$ depending on how it goes over. Like before, we kept coefficient of damping same for all models(0.5) and then changed the driving force (0,0.5,1.2). Also we can see the true chaotic nature of these system especially for FD=1.2. The straight lines indicate that pendulum went over the top and back under many times showing how chaotic the system got. 

![image](https://github.com/user-attachments/assets/ec7f8045-209b-4de4-9121-e639c313f3cc)

Code: 

```python 
theta0 = np.pi/6
omega0 = 0
g = 9.8
l = 9.8
omega = np.sqrt(g/l)

# calculate period T from omega
T = 2*np.pi/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 10x the period
tmax = 10 * T

# we will use a damping constant of 0.5 and explore the impact of
# different driving forces
myq = 0.5

# we set the frequency of the driving force to 2/3 of the natural frequency
OmegaD = 2/3*omega
A = theta0

###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize=(10,4))

# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]

# loop over values of FD
for FD in FDlist:
  # call initialize
  x,v,t = initialize(theta0, omega0, tmax, dt)

  # call calculateP
  pend_time, pend_position, pend_velocity = calculateP(t,x,v,omega,dt,q=myq,FD=FD,OmegaD=OmegaD)


  # plot position versus time in plt.subplot(1,2,1)
  plt.subplot(1,2,1)
  plt.plot(pend_time, pend_position, label=f'q = {myq}, FD = {FD}')

  # plot velocity vs time in plt.subplot(1,2,2)
  plt.subplot(1,2,2)
  plt.plot(pend_position, pend_velocity, label=f'q = {myq}, FD = {FD}')

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic, xeqn, label='Analytic Solution', linestyle='--')

# label axes for subplot(1,2,1) using 16 point font
plt.subplot(1, 2, 1)
plt.xlabel("Time (s)", fontsize=16)
plt.ylabel("Position (m)", fontsize=16)

# add a title and legend for suplot(1,2,1)
plt.title("Position vs Time")
plt.legend()

# label axes for subplot(1,2,2) using 16 point font
plt.subplot(1, 2, 2)
plt.xlabel("Position (m)", fontsize=16)
plt.ylabel("Velocity (m/s)", fontsize=16)

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title("Phase Space Diagram")
plt.legend()

plt.show()
```



