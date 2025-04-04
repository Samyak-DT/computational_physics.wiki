# Purpose 

**The goal of this lab to model the motion of a planet orbiting a star. We will start by modelling the Earth's motion around the Sun, and later we'll expand to all other planets in a two-body systems.** 

# Coding Functions and Modeling Planetary Motion 

We simplified the planetary motion model into a two-body system between the sun and the planet. Also we simplified the orbits into circular motion instead of elliptical orbits that the planets have. We structured our function using these simplifications. 

## Initialize Function 

We made a **initialize** function that does the following 

* Input
  * initial x position, $x_0$
  * initial y position, $y_0$
  * initial x velocity, $v_{0x}$
  * initial y velocity, $v_{0y}$
  * total time, $tmax$
  * time step, $dt$

* The function should:
  *  calculate the number of time steps
  * create the tarr, xarr, yarr, vxarr, vyarr arrays using `np.zeros`
  * set the first value of the xarr array to $x_0$
  * set the first value of the yarr array to $y_0$
  * set the first value of the vxarr array to $v_{0x}$
  * set the first value of the vyarr array to $v_{0y}$

* The function should return the following arrays *in this order*:
  * time array, `tarr`
  * x position array, `xarr`
  * y position array, `yarr`
  * x velocity array, `vxarr`
  * y velocity array, `vyarr`

And the code is given below: 

```python 
def init(x0,y0,v0x,v0y,tmax,dt):
  '''
  Inputs:
    initial x position, $x_0$
    initial y position, $y_0$
    initial x velocity, $v_{0x}$
    initial y velocity, $v_{0y}$
    total time, $tmax$
    time step, $dt$

  Process:
    * calculate the number of time steps
    * create the tarr, xarr, yarr, vxarr, vyarr arrays using `np.zeros`
    * set the first value of the xarr array to $x_0$
    * set the first value of the yarr array to $y_0$
    * set the first value of the vxarr array to $v_{0x}$
    * set the first value of the vyarr array to $v_{0y}$

  Returned Values:
    * time array, `tarr`
    * x position array, `xarr`
    * y position array, `yarr`
    * x velocity array, `vxarr`
    * y velocity array, `vyarr`
  '''
  nsteps=int(tmax/dt)
  xarr=np.zeros(nsteps)
  yarr=np.zeros(nsteps)
  tarr=np.zeros(nsteps)
  vx=np.zeros(nsteps)
  vy=np.zeros(nsteps)
  xarr[0]=x0
  yarr[0]=y0
  vx[0]=v0x
  vy[0]=v0y
  return xarr,yarr,vx,vy,tarr
```

## Distance Function 

We need a **distance** function that calculates the distance between the Earth x and y position. We assume in this simulation that the Sun is located (0,0) as its co-ordinate and that the Sun does not move. 
Therefore, the following function: 

* Input
  * x position, $x$
  * y position, $y$

* The function should:
  *  calculate the distance between the Earth and Sun

* The function should return :
  * the distance $r$

The code is given below: 

```python 
def distance(x,y):
  '''
  Inputs:
    x position, $x$
    y position, $y$

  Process:
    calculate the distance between the Earth and Sun
    r = np.sqrt(x**2 + y**2)

  Returned Values:
    the distance $r$
  '''
  r = np.sqrt(x**2+y**2)
  return r
```

## calculate Function 

We then need a **calculate** function that calculates the position and velocity of the Earth through the numerical methods. We'll do both Euler and Euler-Cromer Method and give the user the choice to use one. We'll do both methods in order to see the difference in a later section. 

The function will need to do the following: 

* Input
  * time array, `tarr`
  * x position, `xarr`
  * y position, `yarr`
  * x velocity, `vxarr`
  * y velocity, `vyarr`
  * time step, `dt`
  * optional argument **cromer** that has a default value of ```True```

* The function should:
  * calculate vx, vy, and time
  * if ```cromer=True```, use the Euler-Cromer method to calculate x and y
  * if ```cromer=False```, use the Euler method to calculate x and y

* The function should return the following arrays *in this order*:
  * time array, `tarr`
  * $x$ position array, `xarr`
  * $y$ position array, `yarr`
  * $v_{x}$ velocity array, `vxarr`
  * $v_{y}$ velocity array, `vyarr`

The code is given below: 

```python 
def calculate(xarr,yarr,tarr,vxarr,vyarr,dt,cromer=True):
  '''
  Inputs:
    time array, `tarr`
    x position, `xarr`
    y position, `yarr`
    x velocity, `vxarr`
    y velocity, `vyarr`
    time step, `dt`
    optional argument **cromer** that has a default value of ```True```

  Process:
    calculate vx, vy, and time
    if cromer=True, use the Euler-Cromer method to calculate x and y
    if cromer=False, use the Euler method to calculate x and y

  Returned Values
    time array, `tarr`
    $x$ position array, `xarr`
    $y$ position array, `yarr`
    $v_{x}$ velocity array, `vxarr`
    $v_{y}$ velocity array, `vyarr`
  '''
  GM = 4 * np.pi**2
  for i in range(1,len(tarr)):
    tarr[i]=tarr[i-1]+dt
    if cromer:
      ax=-GM*xarr[i-1] / distance(xarr[i-1],yarr[i-1])**3
      vxarr[i]=vxarr[i-1]+ax*dt
      xarr[i]=xarr[i-1]+vxarr[i]*dt

      ay=-GM*yarr[i-1] / distance(xarr[i-1],yarr[i-1])**3
      vyarr[i]=vyarr[i-1]+ay*dt
      yarr[i]=yarr[i-1]+vyarr[i]*dt
    else:
      ax=-GM*xarr[i-1] / distance(xarr[i-1],yarr[i-1])**3
      vxarr[i]=vxarr[i-1]+ax*dt
      xarr[i]=xarr[i-1]+vxarr[i-1]*dt

      ay=-GM*yarr[i-1] / distance(xarr[i-1],yarr[i-1])**3
      vyarr[i]=vyarr[i-1]+ay*dt
      yarr[i]=yarr[i-1]+vyarr[i-1]*dt
  return xarr,yarr,vxarr,vyarr,tarr
```
## Make Plot Function 

the make-plot function will need to do the following 

* Input
  * time array, `tarr`
  * x position, `xarr`
  * y position, `yarr`
  * x velocity, `vxarr`
  * y velocity, `vyarr`


* The function should:
  * set the figure size to (15,4)
  ```python
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  ```
  * use the ```plt.subplot``` command to make a plot with one row and three columns.
  * plot y vs. x in the first panel using scatter, and color the points using the time array.  The following code snippet should help.  Note: we are using ```plt.axis('equal')``` so that the x and y axes are on the same scale.  This will make a circle look like a circle.  Also, plot the position of the Sun using a circle.
  ```
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  ```
  * plot xarr, yarr, and the radius (`r = np.sqrt(x**2+y**2) `) vs time in the second plot.
  * plot vxarr, vyarr, and the magnitude of the total velocity  (`v = np.sqrt(vx**2+vy**2) `) vs time in the third plot.
  * be sure to label the axes in each plot, and use the correct units.
  * add a legend to the second and third panels.

* The function does not return anything.

The code is given below: 

```python 
def plot(xarr,yarr,vxarr,vyarr,tarr):
  '''
  Inputs:
    time array, `tarr`
    x position, `xarr`
    y position, `yarr`
    x velocity, `vxarr`
    y velocity, `vyarr`


  Process:
    use the ```plt.subplot``` command to make a plot with one row and three columns.
    plot y vs. x in the first panel using scatter, and color the points using the time array.
    Note: we are using ```plt.axis('equal')``` so that the x and y axes are on the same scale
    plot xarr, yarr, and the radius vs time in the second plot.
    plot vxarr, vyarr, and the magnitude of the total velocity vs time in the third plot.

  Returned Values:
    None
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.xlabel("x-position(AU)")
  plt.ylabel("y-position(AU)")
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,2)
  plt.plot(tarr,xarr,label="x-position")
  plt.plot(tarr,yarr,label="y-position")
  plt.plot(tarr,np.sqrt(xarr**2+yarr**2),label="Total Radius")
  plt.xlabel("Time(yrs)")
  plt.ylabel("Position(AU)")
  plt.legend()

  plt.subplot(1,3,3)
  plt.plot(tarr,vxarr,label="Horizontal Velocity (AU/yrs)")
  plt.plot(tarr,vyarr,label="Vertical Velocity(AU/yrs)")
  plt.plot(tarr,np.sqrt(vxarr**2+vyarr**2),label="Total Velocity(AU/yrs)")
  plt.xlabel("Time(yrs)")
  plt.ylabel("Velocity(AU/yr)")
  plt.legend()
```

## main function 

The main function is just a function that calls the above functions and gives us the needed array for the make plots function. Specifically, the function's 

* Input
  * initial x position, $x_0$
  * initial y position, $y_0$
  * initial x velocity, $v_{0x}$
  * initial y velocity, $v_{0y}$
  * total time, $tmax$
  * time step, $dt$
  * optional argument **cromer** that has a default value of ```True```

* The function should:
  * call **initialize**
  * call **calculate**
  * call **make_plots**


* The function should return the following arrays *in this order*:
  * time array, `tarr`
  * $x$ position array, `xarr`
  * $y$ position array, `yarr`
  * $v_{x}$ velocity array, `vxarr`
  * $v_{y}$ velocity array, `vyarr`

```python
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  '''
  Inputs:
    initial x position, $x_0$
    initial y position, $y_0$
    initial x velocity, $v_{0x}$
    initial y velocity, $v_{0y}$
    total time, $tmax$
    time step, $dt$
    optional argument **cromer** that has a default value of ```True```

  Process:
    call **initialize**
    call **calculate**
    call **make_plots**


  Returned Values:
    time array, `tarr`
    $x$ position array, `xarr`
    $y$ position array, `yarr`
    $v_{x}$ velocity array, `vxarr`
    $v_{y}$ velocity array, `vyarr`
  '''
  xarr_in,yarr_in,vx_in,vy_in,tarr_in = init(x0,y0,v0x,v0y,tmax,dt)
  xarr,yarr,vxarr,vyarr,tarr=calculate(xarr_in,yarr_in,tarr_in,vx_in,vy_in,dt,cromer=cromer)
  plot(xarr,yarr,vxarr,vyarr,tarr)
```
## Running the function 

In order to run the simplified model, we need to use Kepler's Third Law and estimations in order to simplify the inputs we'll give to the model. Kepler's Law gives us a very good conversion between distance (AU) and period (yrs) with the relationship

$$ P^2 (yrs)  \propto a^3 (AU) $$ 

And in the Solar system makes to be that we can write that $P^2 (yrs) = a^3 (AU)$. Therefore, for the Earth, our distance input will be 1 AU. Time period will be 1 year. Since the Sun is in origin, we'll keep the Earth as (1,0) meaning the velocity will be (0, $2 \pi$ ). And this results in the following graph: 

![image](https://github.com/user-attachments/assets/64fc32f4-1fb6-45b3-984b-d87314c46175)

We see a stable model for a circular orbit of the Earth for one year. 

Code: 

```python 
x0 = 1 # initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.001# time step in years

# call main
main(x0,y0,v0x,v0y,tmax,dt)
```

# Model Experimentation 

Now that we have made a successful model of planetary motion. Now we'll vary different parameters of the model to see any differences. 

## Modifying the initial velocity

Now we want to see what happens if the Earth's velocity is increased while keeping the distance same? What happens if the Earth's velocity is decreased? We just adjust the initial velocity but also need to change the tmax as the change in velocity will affect how long it will take to do one revolution. 

![image](https://github.com/user-attachments/assets/ab988005-65ea-4ebe-b6f3-aebe304d6818)

The above image  shows what happens if the Earth's velocity increased. It shows that the Earth takes a elliptical orbit with the average distance to the Earth being larger than 1 AU. 

Code: 

```python 
# write your code here to increase the initial velocity by one

x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi+1 # initial y velocity in AU/yr
tmax = 2.2# time in years
dt = 0.001# time step in years

# call
main(x0,y0,v0x,v0y,tmax,dt)
```
Now if we keep the velocity as less, the orbit again becomes elliptical but now the average distance is smaller than 1 AU. 

![image](https://github.com/user-attachments/assets/d4c7bd6d-956f-47e5-9abe-ec41914e31c9)

Code: 
```python 
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi-1 # initial y velocity in AU/yr
tmax = 1# time in years
dt = 0.001# time step in years


# call
main(x0,y0,v0x,v0y,tmax,dt)
```

## Stability of the Orbital Model 

We want to check if the model is stable for longer periods of time. We tried to check if the orbits remain stable for 2, 3 and 4 years respectively. And as you'll see below, the orbit remains relatively stable (though you can see some small disturbance in the total orbit if you look closely enough). 

![image](https://github.com/user-attachments/assets/0fbf7ea8-0c23-45c9-85ba-565a90d1aa21)

Code: 
```python 
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi # initial y velocity in AU/yr
tmax = 4# time in years
dt = 0.001# time step in years


# call main
ts = [2,3,4]
for t in ts:
  main(x0,y0,v0x,v0y,t,dt)
```

## Euler vs Euler-Cromer Method 

We want to see if the Euler Method is good for numerically approximating planetary models like this. If we look like at the picture below, we can see that as the time increases the distance between the Sun and the Earth. This is similar behavior to when you approximate oscillatory motion by the Euler method, you'll see the amplitude of the motion also increases by the time. It's because the energy of the system increases under the Euler Method

![image](https://github.com/user-attachments/assets/9dac8d8b-2a53-4234-b51b-5197dd88f9a4)

Code: 
```python 
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi # initial y velocity in AU/yr
tmax = 4# time in years
dt = 0.001# time step in years

# call main
main(x0,y0,v0x,v0y,tmax,dt,cromer=False)
```

# Adapting the Model to Other Planets in the Solar System 

The orbital parameters of the Solar system is given below: 

| Planet | Orbital Radius (AU) | Eccentricity | Mass (kg) |
|-------|---------|--|--|
|Mercury | 0.39 | 0.206 |2.4E23 |
| Venus | 0.72 |0.007|4.9E24 |
|Earth | 1.00 | 0.017|6.0E24 |
| Mars | 1.52 |0.093| 6.6E23 |
| Jupiter | 5.20 |0.048| 1.9E27|
| Saturn | 9.54 |0.056|5.7E26 |
| Uranus | 19.19 |0.046|8.8E25|
| Neptune | 30.06 |0.010|1.03E26|
|Pluto | 39.53 | 0.248|1.3E22|

We need to first factor in eccentricity and then we need to calculate the velocity at that point and then we can put all the planets in the model. If you see the image below, you can see that all of the orbits are nicely approximated except Mercury. 

Mercury: 

![image](https://github.com/user-attachments/assets/a56d88c5-8c6d-4679-97fb-a54f124f67f5)

Venus: 

![image](https://github.com/user-attachments/assets/11873b39-d53c-41ef-b53a-a49f60612b43)

Earth: 

![image](https://github.com/user-attachments/assets/d5fa50c8-e9fb-4475-9f25-2f0ef13226bf)


Mars: 

![image](https://github.com/user-attachments/assets/99171556-a542-4889-800e-c7617f175f81)

Jupiter: 

![image](https://github.com/user-attachments/assets/f6ed601a-5283-4e3e-8170-df5dcdfc3d7e)

Saturn: 

![image](https://github.com/user-attachments/assets/1813ff98-69a8-4c76-a4ea-31052edd30d3)

Uranus:

![image](https://github.com/user-attachments/assets/bec06b52-5d1a-408b-afc3-75266c161b3c)

Neptune: 

![image](https://github.com/user-attachments/assets/e32f0323-aafd-4103-b195-bb5992e6d036)

Pluto: 

![image](https://github.com/user-attachments/assets/32e0db8a-b824-46a5-95d5-38ebb1bcf492)
 
Code: 
```python 
name=np.array(["Mercury","Venus","Earth","Mars","Jupiter","Saturn","Uranus","Neptune","Pluto"])
mass=np.array([2.4E23,4.9E24,6.0E24,6.6E23,1.9E27,5.7E26,8.8E25,1.03E26,1.3E22])
axis=np.array([0.39,0.72,1,1.52,5.2,9.54,19.19,30.06,39.53])
ecc=np.array([0.206,0.007,0.017,0.093,0.048,0.056,0.046,0.010,0.248])
r_max = axis * (1 + ecc)
mass_sun = mass/2E33
v_min = 2 * np.pi * np.sqrt( ((1 - ecc) / r_max )* (1 + mass_sun))
periods=np.sqrt(axis**3)
print("Order of the Graphs:")
for r,v,p,n in zip(r_max,v_min,periods,name):
  print(f"{n}")
  main(r,0,0,v,4*p,0.01)
```

