# Introduction 

There are many problems when we try to model certain phenomena happening in nature. One of the most common yet powerful ways to get insight of a system, dataset or model is to solve the ordinary differential equations (ODEs) that these processes follow with the unique boundary conditions each particular model presents. Problems like projectile motion, harmonic motion, mechanics, random processes benefit from the power of computation in order to get more realistic and accurate models for these problems. And these models come in handy as not all ODEs we encounter in reality can easily be solved analytically and might need numerical methods to solve the methods. 

<p align='center'>
  <img src="https://github.com/user-attachments/assets/5a7055a7-5c95-4900-beee-3e515d0d3d59" width=75% height=75%>
  <br></br>
  Image: Euler Method for approximating a function
</p>


The Euler Method is the most basic explicit method of using numerical methods and a mainstay in computational physics to model simple processes. It is a method where we take a function we want to know its values between a certain interval that we know of. For this method, we must have a point in the function where we do know the value of the function and the rate of change (the initial conditions). Then we take a very small step, such that the rate of the change between the steps is basically the same. Then we'll approximate the the value of the function at that step and its rate of change using the initial conditions we have. Then we take another small step, and then we'll calculate the value and the rate of change at that point with the values we calculated just now. Then we go step by step until we cover the interval. Mathematically, 

$$ y_{n+1} = y_n + h f(x_n , y_n) $$

where the $y_{n+1}$ is the value of the function at the step, $y_n$ is the value of the function at the initial point, h is size of the step taken and $f(x_n , y_n)$ is the derivative function with the initial conditions put in. There are some limitations to using just the basic Euler method, especially for models concerning oscillatory and circular motion. Also the accuracy of the models depend on the timestep taken in the model. The smaller the timestep is, the better the model is at the cost of more computations needed for the model. But this numerical method should be sufficient for the model we'll try to make for this project. 

Ski jumps is just when a skier goes down a incline and then goes on a ramp in order to launch themselves in the air and then eventually touches the ground. It's similar to the projectile kinematics we've done in our Gen Phys classes. The stark differences is that we'll need to account for air resistance in our model and as we'll see that air resistance definitely does make a lot of difference. Many people might think that it might just be drag but skiers also experience lift as we move through the air. Therefore, we have to take into account both drag and lift and how it affects the motion of the skier. 

In our project, we'll try to model the motion of a skier going down at Lake Placid in New York. These jumps were built for the 1980 Winter Olympics. There are two ski jumps, the k-90 and the k-120. The k-120s are rarely used with it not being used for several years as the conditions needs to be just right for skiers to use these ski jumps. Any rain might cause the ice to melt on this . All the relevant information that we need about this ski jumps is given below: 

|Parameters | Value | 
|-----------|-------|
| In Run Length | 98 m | 
| In Run Angle | ~30 degrees | 
| Take-Off Length | 6.9 m | 
| Take-Off Angle | -11 degrees | 
| Landing Angle | ~30 degrees | 
| Hill Size | 128 m |

# Part I: Sliding Down the Incline 

## Model:

<p align="center">
  <img src="https://github.com/user-attachments/assets/d51d0ef3-dff3-4f02-9b4b-0553e2376fbe">
</p>

From Newton's Second Law of Motion, 

$$ \Sigma F = m a $$

Splitting into horizontal and vertical components, 

$$ \Sigma F_x = m a_x $$

$$ \Sigma F_y  = m a_y $$

From the force-body diagram (FBD), we can look at what forces will affect the vertical and horizontal components. 

Vertical Components: 

$$ F_N + F_{gy} = m a_y$$ 

We know that the skier only skids only goes down the incline, meaning he doesn't move in the  y-direction. Therefore, $a_y = 0$. 

$$F_N + F_{gy} = 0 $$

$$F_N - m g cos(\theta) = 0 $$

$$F_N = m g cos(\theta)$$

Horizontal Component: 

$$F_{gx} - F_f - F_D = m a_x$$ 

$$m g sin(\theta) - \mu_k F_N - B_D v v_x = m a_x$$ 

Since $F_N = m g cos(\theta)$ and since the skier will move only horizontally so $v=v_x$

$$m g sin(\theta) - \mu_k m g cos(\theta) - B_D v_x^2  = m a_x $$

$$a_x = g sin(\theta) - \mu_k g cos(\theta) - \frac{B_D v_x^2}{m}$$

where, 

$$B_D = \frac{1}{2} * C * \rho * A$$

where, $B_D$ is the drag parameter, C is the coefficient of drag, $\rho$ density of the air, which we kept as 1.225 $kg/m^3$, A is the cross-sectional area of the skier. 

### Assumptions

For the cross-sectional area, I simplified the area of the person as a rectangle but as we know skier usually crouch to make their cross-section smaller. So I took the height of the skier as 6ft and then doing crouched, I took off 2ft, so 4ft (1.22m) and for the width I put in the width of a skier as 0.45m. Also for the mass of the skier I put in 75 kg. 

## Analysis: 

## Results:

# Part II: The Jump! 

## Model: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8a4b840-2b32-4e8e-bb61-201facf08df9">
</p>

From Newton's Second Law of Motion, 

$$ \Sigma F = m a $$

Splitting into horizontal and vertical components, 

$$ \Sigma F_x = m a_x $$

$$ \Sigma F_y  = m a_y $$

From the force-body diagrams, 

Horizontal Component: 

$$F_{Dx} + F_{Lx} = m a_x$$ 

$$- F_D cos(\phi) - F_L sin(\phi) = m a_x$$

$$ - B_D v v_x - B_L v v_y = m a_x$$ 

$$ a_x = - \frac{B_D}{m} v v_x  - \frac{B_L}{m} v v_y$$

Vertical Component: 

$$F_G + F_{Dy} + F_{Ly} = m a_y$$

$$ - m g - F_D sin(\phi) + F_L cos(\phi) = m a_y$$ 

$$ - m g - B_D v v_y + B_L v v_x = m a_Y$$ 

$$ a_y = - g - \frac{B_D}{m} v v_y  + \frac{B_L}{m} v v_x$$ 

$B_L$ and $B_D$ are very similar with the only difference between being that instead of coefficient of drag $C_D$, it's coefficient of lift $C_L$. The other parameters (C, $\rho$ ) are kept the same as in Part I. 

Therefore, from the acceleration equations of both components, we can use the Euler numerical methods to get the positions and velocities of both components through the timesteps. 

### Assumptions: 

For this assumptions, the skier stretches his full body out but he's angled very steeply against the ground, decreasing the cross-sectional area of the skier. I went with 5ft(1.5m) while keeping the length the same (0.45m) as  in Part I. 

## Analysis:  

## Jumping Without Lift and Drag 

## The Effect of Drag on the Trajectory of the Skier 

## The Effect of Lift on Trajectory of the Skier 

## Toward a More Realistic Model: Drag and Lift 

# The Effect of Angle Relative to the Horizontal 

# Summary 