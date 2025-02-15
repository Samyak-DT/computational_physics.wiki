# Purpose

The goal of this lab is to use the **Euler method** to model system that are changing with time.  If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using  tiny intervals of time.  This is the basic idea behind the Euler method.

# Background 

## What is an Ordinary Differential Equations (ODE) ?

Ordinary Differential Equations is a class of differential equations that is only dependent on only a single independent variable. There are many different types of ODEs which all have different ways and methods to solve them. We have solve ODEs through separation of variables, integrating factors and characteristic equations for certain types of differential equations. But many real-world problems can't be solved using these methods and need numerical analysis like the Euler Method and other techniques to solve these problems in real life.

## What is a Taylor Expansion and its uses? 

Taylor Expansion of a function is an infinite sum of terms that is expressed in the terms of the function and its derivatives. It takes the following form:

$$ f(a) + \frac{f'(a)}{1!} (x-a) + \frac{f''(a)}{2!}(x-a)^2 + \frac{f'''(a)}{3!}(x-a)^3 +.... = \sum^{\infty}_{n=0}{\frac{f^{n}(a)}{(x-a)^n}} $$

Some of the Taylor series of famous polynomial are: 


$$\frac{1}{1-x} = 1 + x + x^2 + x^3 + x^4 + .... = \sum^{\infty}_{n=0} x^n $$

$$ e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + ....l = \sum^{\infty}_{n=0} \frac{x^n}{n!} $$

$$ sin(x) = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \frac{x^9}{9!} + .... = \sum^{\infty}_{n=0} (-1)^n \frac{x^{2n+1}}{(2n+1)!} $$

$$ cos(x) = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \frac{x^8}{8!} + .... = \sum^{\infty}_{n=0} (-1)^n \frac{x^{2n}}{(2n)!} $$

The main uses of the Taylor Series is to approximate functions. The more terms you take for a function's approximation the more accurate it will be. While the above examples are pretty simple to use other methods to solve problems, Taylor expansion is helpful for other functions that are hard to simplify.

## The General Form of the Euler Method and its Usefulness and Approximating a Differential Equation 

Euler Method is a numerical procedure for solving ODE. In this method, we take a point for which we know the value of the function. Then, we calculate the slope at the given point. Then we take a certain step from which we use the slope from the previous point to get the new value of the function at the new point after the step. Repeat this process until you get to a intended point, where you get an approximated solution step by step. Mathematically 

$$ y_{n+1} = y_n + h f(x_o , y_o) $$

where h is the step you take in the x-direction and n is the number of the steps. As you can see these types of numerical methods calculate values step in step and give us an approximate value. But these methods are still are very useful in real-world problems wher no analytical solutions can be done. And this is the numerical methods we'll use to evaluate our labs too. 

# Lab(s) 

## Euler Method for Uranium Decay 

### Radioactive Decay

We will use the Euler method to calculate how many radioactive nuclei survive as a function of time.  We talked about Uranium 235, but this could apply to any radioactive nuclei.  In fact, this could apply to anything that is experiencing an exponential decay.

#### Differential Equation Described How $N_U$ Changes With Time

The equation that describes how the number of surviving nuclei changes with time is:

$$ \frac{dN}{dt} = - \frac{N}{\tau} $$

where
* N = number of nuclei present
* $\tau$ = half-live of the nuclei

We can solve this particular Ordinary Differential Equation by separating variables and integrating:

1. Separate variables
$$\frac{dN}{N} = - \frac{dt}{\tau}$$
2. Integrate
$$\int_{N_0}^N \frac{dN}{N} = - \int_0^t \frac{dt}{\tau}$$
$$ln(N/N_0) = -\frac{1}{\tau} t$$
3. Raise each side to the exponential
$$e^{ln(N/N_0)} = e^{-\frac{1}{\tau} t}$$
$$N/N_0 = e^{-\frac{t}{\tau}}$$
4. This gives the analytic solution to how the number of nuclei changes with time:
$$N(t) = N_0 e^{-\frac{t}{\tau}}$$

So although we can solve this equation analytically, it is a nice example to use for illustrating how the Euler method works.

### Euler Method

We can write the Taylor Expansion for $N(t)$ as

$$ N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t $$

We can then substitute $\frac{dN}{dt} = - \frac{N}{\tau}$ to get

$$ N(t + Δt) ≈ N(t) - \frac{N}{\tau} \Delta t $$

Below you will write the functions that we need to calculate how the number of surviving Uranium nuclei ($N_U$) changes with time.

Uranium decay can be defined by the equation 

## Coding 

In order to code this, we needed two functions 

An ***initialization function*** that took the following as its inputs: 

* Parameters (Inputs)
  * N0 = initial number of nuclei
  * tau = decay half-life of the nuclei
  * tmax = how long to calculate N and time
  * dt = the time step to use for advancing the system

* Process
  * calculate nsteps (this is tmax/dt), and make sure nsteps in an integer.
  * define arrays for time *t* and the number of surviving nuclei *n_nuclei*.  These array should initially be set to zero, and they should have be *nsteps* long.
  * set the first element of *n_nuclei* to N0

* Returned Values
  * *t, n_nuclei* arrays

```python 

def init(N0,tau,tmax,dt):
  '''Function for initializing the parameters and create a time-array
  Parameters:
    N0 = initial number of nuclei
    tau = decay half-life of the nuclei
    tmax = how long to calculate N and time
    dt = the time step to use for advancing the
  Returns t: Time Array , n_nuclei arrays: Initial no of nuclei
  '''
  nsteps=int(tmax/dt)
  t = np.zeros_like(np.linspace(0,tmax,nsteps))
  n_nuclei=np.zeros_like(np.linspace(0,tmax,nsteps))
  n_nuclei[0]=N0
  return t,n_nuclei

```
 
Then we needed a ***calculation function*** that did the Euler calculation stepwise for the time and number arrays made in initialization function. This function would need: 


* Parameters(Inputs)
  * time array, *t*
  * array containing the number of surviving nuclei at each time step, *n_nuclei*
  * dt
  * tau
* Process
  * loop over arrays and calculate the Euler calculation
  * Add the following Euler Calculation to the n_nuclei array and update the t array according to the steps its running
* Returned Values
  *  *t, n_nuclei* arrays
 
```python 
def calc(t,n_nuclei,dt,tau):
'''
Function that calculates the step-by-step Euler Calculation 
Parameters: 
t: time-array generated by the init() function 
n_nuclei: nuclei-array generated by the init() function 
dt: time-steps taken by the function 
tau: decay half-life of the nuclei 
Returns the calculated time and nuclei arrays with the decay in for the specified time period
'''
  for i in range(1,len(t)):
    n_nuclei[i]=n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i]=t[i-1]+dt
  return t,n_nuclei
```

### Input and Visualization 

We put an example where we started with 100 nuclei with a half-life decay of 1 second with the maximum time being set to 5 seconds with a timestep of 0.05 seconds. 

```python 
# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05

# call initialize function
t_in,nuclei_in=init(N0,tau,tmax,dt)

# call your calculate function
t,nuclei=calc(t_in,nuclei_in,dt,tau)
```

We make a plot of nulcei vs time and also put in a analytic solutions as line to compare the numerical vs analytical solutions. As we can see the analytical and numerical solutions are pretty much in ilne with each other.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/9047fd5a-ebaf-49fb-a2b8-8966c6d89bf4" />
</p>

**Code:** 

```python 
# plot the number of nuclei versus time using black squares
plt.plot(t,nuclei,'ks',label="Euler Approximation")
# plot the analytic solution using a solid black line
# Analytic Solution:  N(t)=N0*e^(-t/tau)
plt.plot(t,N0*np.exp(-t/tau),'k-',label="")
plt.xlabel("Time")
plt.ylabel("No of undecayed atoms")
```

## How Timesteps Affect the Accuracy of Approximation of Euler Method 

After plotting the Nuclear Decay graph using the numerical method, we wanted to find how those timesteps and changing the value or width of them will affect the accuracy of the Euler method in relation to the analytical method. We therefore, took the same initial values as above, but we added two additional plots which is the Euler Calculation with but with timesteps of 0.2 and 0.5 seconds to see the effect the larger timesteps. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/adde3cb8-28b2-4e5a-b809-503efd582a7d" />
</p>

As we can see, the larger timesteps, makes the approximation more and more off with the analytical solution. We can see while the analytical line and 0.05 second timestep are pretty much equal, the 0.2 and 0.5 timestep plots have much more deviation from the analytic plot. 

**Code:**

```python 
##########################################################
## code to get number of nuclei and time for dt = 0.05 s
##########################################################
# initialize the arrays
dt=0.05
t_in,nuclei_in=init(N0,tau,tmax,dt)
# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)

t1,nuclei1=calc(t_in,nuclei_in,dt,tau)

##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################


# initialize the arrays
dt=0.2
t_in,nuclei_in=init(N0,tau,tmax,dt)
# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
t2,nuclei2=calc(t_in,nuclei_in,dt,tau)

##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################


# initialize the arrays
dt=0.5
t_in,nuclei_in=init(N0,tau,tmax,dt)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
t3,nuclei3=calc(t_in,nuclei_in,dt,tau)

# code to plot the 3 different results
plt.plot(t1,nuclei1,'bs',label="Timestep-0.05s")
plt.plot(t2,nuclei2,'g*',label='Timestep=0.2s')
plt.plot(t3,nuclei3,'r.',label="Timestep=0.5s")
# code to plot the analytic solution
plt.plot(t,N0*np.exp(-t/tau),'k-',label='Analytic Solution')
# include a legend
plt.legend()
# label your axes
plt.xlabel("Time")
plt.ylabel("No of undecayed atoms")
# add a title
plt.title("Radioactive Decays and Different Approximation in Timesteps")
```