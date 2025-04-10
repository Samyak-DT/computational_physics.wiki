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

In our project, we'll try to model the motion of a skier going down at Lake Placid in New York.

# Part I: Sliding Down the Incline 

## Model:

<p align="center">
  <img src="https://github.com/user-attachments/assets/d51d0ef3-dff3-4f02-9b4b-0553e2376fbe">
</p>

From the above diagram and Newton's Second Law 

## Analysis: 

## Results:

# Part II: The Jump! 

## Model: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8a4b840-2b32-4e8e-bb61-201facf08df9">
</p>
https://github.com/user-attachments/assets/e8a4b840-2b32-4e8e-bb61-201facf08df9

## Analysis:  

## Jumping Without Lift and Drag 

## The Effect of Drag on the Trajectory of the Skier 

## The Effect of Lift on Trajectory of the Skier 

## Toward a More Realistic Model: Drag and Lift 

# The Effect of Angle Relative to the Horizontal 

# Summary 