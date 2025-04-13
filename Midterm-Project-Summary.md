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

## Model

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

## Analysis 

For Part I, we need to model kinematic motion of an object that is sliding down an incline. In order to model this, we need a couple of different functions that we need to call in conjunction to each other. We have the `get_B2` function which takes on the cross-sectional area, the coefficient of drag and density of air to calculate the drag parameter of the skier. We also have the `a_x` function that takes in velocity, drag parameters, mass of the skier, angle of the incline and coefficient of kinetic friction to give you the acceleration. `get_B2` will be only be used once to get the input parameters of B2 while `a_x` will be called multiple times under `calculate` function. 

The `calculate` function is the where the Euler method takes place. It takes in the initial conditions (initial position and velocity) and all the other input parameters (mass of the skier, angle of the incline, cross-sectional area and timestep). Then we'll initialize all the initial conditions into arrays and then using the Euler Method slowly calculate the position and velocity arrays. Since  we're taking into account air resistance, we need to keep a loop condition where it reaches the end of the slope as the x-component is aligned to the slope. 

The `plot` function is what takes the calculated arrays from the `calculate` function and then plots them into graphs of position, velocity and acceleration vs time. 


## Results

When we run through the program, we get the following graph: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/6d800b79-08d0-401a-b039-2a2ae9d70a80">
</p> 

As we can see in the graphs, the positions vs time is moving faster and faster as time goes on. This is supported by the velocity which is increasing more and more during the inrun slope. But as we can see that the slope of the velocity vs time is decreasing meaning while velocity is increasing, it is increasing a slower rate. This is confirmed by acceleration by time graph which shows acceleration going down. 

Which makes sense since drag increases as velocity increases, so if we continued the model further, we would see the acceleration go down further until it reaches zero and the velocity becomes constant and the slope of position vs time graph becomes constant. The skier reached the end of the inrun slope in 7.10 seconds and reached the final velocity of 25.14 m/s. while acceleration went from 4.31 m/s^2 to 2.33 m/s^2. 

According to this [article](https://www.nbcolympics.com/news/mens-downhill-pace-be-fastest-olympic-history), downhill ski races average between 60-70 mph while top speed go up to and in the range of 75-90 miles. Converting into m/s, we get 26.8 m/s. Which is pretty close to the final velocity of 25.14 m/s that we get. 


# Part II: The Jump 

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

For this assumptions, the skier stretches his full body out but he's angled very steeply against the ground, decreasing the cross-sectional area of the skier. I went with 5ft(1.5m) while keeping the length the same (0.45m) as  in Part I. For this we used Gardan+2017, in order to get the coefficient of drag and lift as 0.8 and $1.2 \times 0.8 = 0.96$ which we'll feed into `get_B2` to the lift and drag parameter when we account for both drag and friction. 
## Analysis

Part II is a bit more complicated to analyze and make a model out of than Part I. In addition to the skier being in air, meaning both horizontal and vertical components of acceleration are taking effect, we also Since the skier has a line of motion, we need to take that into account while doing the calculations. 

First of all, we need to take into account that while the skier is traveling through the air, the height of the slope also changes. Therefore, we need to take into account, how much the slope decreases, as the skier moves horizontally. This is important as through each step, we need to compare the skier height to the height to the slope to end the simulation at the point where the skier height and the height of the hill matches. Therefore, the `get_hill_height` function has the parameter of the horizontal distance of the skier and returns the vertical height of the hill through some trigonometry. 

We have acceleration in both horizontally and vertically we need two acceleration functions `get_ax_part2` and `get_ay_part2` which both takes in the horizontal and vertical velocity, the coefficient of lift and drag and the mass of the skier through using the two different formulas of acceleration we derived in the model in Part II. 

Then we have `calculate_pt2` function which basically is the main function where all the calculations for position, velocity and acceleration take place. It takes in the initial conditions (initial x and y position, x and y velocity) , the timestep of the model, the coefficient of drag and lift and mass of the skier. It first initializes all the initial conditions and then using `get_ax_part2` and `get_ay_part2` to get the acceleration horizontally and vertically and using these in the Euler method, we can get the position and velocity arrays of both components. We loop this over the condition of a while loop until the vertical position of the last calculated array is greater than `get_hill_height` value of the last calculated horizontal distance.

Then there's the `make_plots` and `plot_trajectory` which takes in the calculated functions done by `calculate_pt2` and then gives us graphs. `make_plots` gives us plots of the position, velocity and acceleration of x and y component in a nice 3x2 format with horizontal component plots on the left and vice versa. `plot_trajectory` meanwhile plots the actual trajectory of the skier and also shows the slope of the hill. 

The `main` function is where all the functions gets called and the the results are shown. This also connects the results we got from Part I to Part II. It takes in cross-sectional area of the skier, coefficient of drag and lift. There's also optional parameters to change the timestep, the perpendicular velocity at the ramp and whether to display all the plots. 

From the first part we know that the final velocity In Part I is 25.14 m/s We put that as our initial velocity. We now that the angle of the jump is -11 degrees. So we divide that initial velocity into its horizontal and vertical components. We give 2m/s as how fast the skier pushes off perpendicular to the slope at the run which we also divide into horizontal and vertical component to add to velocities we calculated earlier. We also give 2m above the slope height as the incline at the end is about 2 meters high 

Then we call `calculate_pt2` function with all the initial conditions and we have a conditional to `plot_trajectory` and `make_plots` if the the Boolean `plotflag` is True. 

Since, there's a lot of different aspects to Part II of this problem, we'll divide into different sections testing the model with and without drag and force to see how it deviates from the simple model of kinematics and how the final result with both life and drag is realistic.  

## Jumping Without Lift and Drag 

First we test the model without any drag or lift. It should behave like any kinematics problems we've done without taking into account air resistance. Just that we do the kinematics problem down the incline. 

<p align="center">
<img src="https://github.com/user-attachments/assets/eefcb15d-d53d-49cd-b2a9-1a22e3551dec">
<br></br>
Skier Trajectory Without Lift or Drag
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/0d3af54b-b15f-4f65-a751-35215925b7ec">
<br></br>
</p>

As we can see above, it is just as predicted, it acts like a kinematics problems not taking into account air resistance. The horizontal position is increasing steadily since we have no forces acting on the horizontal side, meaning that it has a constant speed and no acceleration. As for the vertical side, its position in a parabolic arc, as its velocity decreases as a constant since the acceleration is just acceleration due to gravity is 9.8 m/s^2. 


## The Effect of Drag on the Trajectory of the Skier 

Now we put in some drag in but no lift that the skier can gain from the angle. It will be interesting to see how the trajectory will be affected. 

<p align="center">
<img src="https://github.com/user-attachments/assets/7b8cdef2-95d8-4a60-9068-028843ee0126">
<br></br>
Skier Trajectory when only drag is taken into account 
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/1686c78a-9a60-448d-95b1-a1a8948ab2c5">
<br></br>
</p>

As you can see keeping drag into the model, does effect the model by quite a bit. The horizontal distance has shortened by about 10m. You can see the horizontal velocity decreasing as the drag force goes against the motion. You can also see the horizontal acceleration increasing as time goes on. This is because the drag force is decreasing the horizontal velocity and as the velocity decreases the drag force is also decreasing so the acceleration is increasing. 

Another interesting side effect is that since the main motion in the vertical direction is going down, the drag force resists that and points up. This can be seen by that the initial vertical acceleration being higher than -9.8 m/s^2. In this model, you can see the initial drag force unable to fully overcome the acceleration due to gravity, therefore the vertical acceleration is still in the negative and the skier accelerates downwards. But as time passes, and the vertical velocity increases, the drag force increases in the opposite direction therefore, we can see the the vertical acceleration increases. We can't see it in this model but if the skier had more initial speed, he could have much more time in the air at which drag force will increase more and more until the drag force matches gravitational force and the skier will fall at a constant velocity called terminal velocity. 

## The Effect of Lift on Trajectory of the Skier 

Now we'll put the model if we take into account lift and what changes it makes on the trajectory. 

<p align="center">
<img src="https://github.com/user-attachments/assets/f5b0504a-12f3-41f7-8ba4-eb15f6cc09bd">
<br></br>
Skier Trajectory with only Lift
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/ec420441-a9e8-45f2-beca-c805c2338798">
<br></br>
</p>

With only lift, at first it looks like a normal trajectory until it becomes almost parallel to the slope of the trajectory. It never touches the hill and I needed to constrain the model into modeling till the vertical height is zero or else the model breaks. As we can see the most interesting thing is to see the horizontal and vertical acceleration. The Horizontal Acceleration goes up until it reaches a peak at about 5 m/s^2 while the vertical acceleration goes up from the negative to the positive. Therefore, you can see the vertical velocity reach a low and then start increasing at the end. It is interesting to see how would the model handle longer time periods with a lighter mass and if it would never touch the ground (I assumed that vertical height zero everywhere is land and therefore the model ends). 

## Toward a More Realistic Model: Drag and Lift 

Now we put both drag and lift to see how both will interact and see what the result will look like. 

<p align="center">
<img src="https://github.com/user-attachments/assets/c272812a-b594-4a63-86a6-718ad9d41bab">
<br></br>
Skier Trajectory with both Drag and Lift 
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/7edc7a43-405e-41bf-9dec-c27f09f1f7d8">
<br></br>
</p>

What is interesting to see is that, except the one with only lift, this one with both lift and drag reaches the longest horizontal distance it reaches b(~80m). Therefore, the putting air resistance into account, lift made more of a pronounced effect than drag, meaning it went further than the simple kinematic model without any drag or lift (~60m). Also the hoizontal velocity and acceleration was interesting to see as horizontal velocity decreases until at about 2.5 seconds, the velocity went back up. This was explained through the fact that horizontal acceleration was increasing from a negative value until it went positive at about 2.5 seconds. 

Another interesting is to look at vertical velocity and acceleration. Compared to the model with just drag, the velocity went down much slower. Also the initial acceleration was lower than with just drag, but it also took longer for the acceleration to increase by the sam amount than in the model with only drag. Therefore, when accounting for drag might mean lower terminal velocity for the skier but longer time to reach that terminal velocity, which might cancel each other out but need more testing for it. 

# The Effect of Angle Relative to the Horizontal 

One thing we have not taken into account is the what the angle of the skis are relative to the horizontal, which will affect the ratio between lift and drag. Some papers like Garden+2017 and Journal of Biomechanics have estimated the lift to drag ration by using wind tunnel and numerical simulations. We are going to use these ratios to show all the trajectories taken by the skier all else being equal, varying the angle of skies by the changing the coefficient of drag and lift ratios. 

<p align="center">
<img src="https://github.com/user-attachments/assets/672ba4f9-9906-4677-8562-8b7d76ee305e">
<br></br>
Skier Trajectory with varying angle relative to the horizontal
</p>

As we can see, the angles of the skies relative to the horizontal does make a very difference in the finishing spots for the skier. As we can see in the above graph the bigger the angle, the more distance it covers. The most distance covered is with the angle of 36.5 degrees to the horizontal while the least distance is covered by 14 degrees to the horizontal. We can see the table below for more precise values  of distance. 

| Angle ($\alpha$) | Drag Coefficient (CD) | Lift Coefficient (CL) | Final X-position(m) | Final Y-position(m) | Total Displacement(m) | 
|--- | --- | --- | --- | --- | --- | 
| 14.0 | 0.7 | 0.6 | 71.0 | 22.7 | 83.2 |
| 21.5 | 0.7 | 0.8 | 80.8 | 16.6 | 94.7 |
| 29.0 | 0.8 | 1.0 | 86.7 | 13.9 | 101.2 | 
| 36.5 | 1.0 | 1.3 | 97.2 | 7.87 | 113.3 | 

As you can see there's a lot of variation between the angles. The range of total displacement of 30.1 m with the horizontal displacement range is 26.2 m while the vertical displacement range is 14.8 m. In kinematics without air resistance, 45 degrees is the best angle for the max range for any object trajectory and the above results still support that. But we need more drag-lift ratios about angles close to and over 45 degrees to test this assumption and if the best angle is higher or lower than 45 degrees.  

# Summary 

The goal of the project is to use the Euler Method to make a model that represents the Placid Lake ski jump in New York. For Part I, the results was just like the simple incline plane motion with the added complexity of the drag force slowing the skier a bit down. For Part II, we used all the different possibilities with drag and force. When there's no drag or lift, it looks a simple kinematic problem that is on a incline plane. With only drag, it definitely causes the horizontal range to drop as the drag slows the horizontal speed. When there's only lift, the skier trajectory becomes almost parallel to the slope and never touches the hill till it reaches the ground after the hill ends. With both drag and force, the lift has more influence than the drag force and therefore, the model with both lift and drag covers more distance than the perfect kinematic model without drag or lift. 

We then took into account how the angle of the skies to the horizontal will affect the trajectory by using the values given to us by papers like Garden+2017 and the Journal of Biomechanics. They gives us different drag-lift ratio for different angles of the skies to the horizonal and seeing a lot of difference and seeing that the greater angle the skies are to the horizontal, the greater the range is up to 36.5 degrees. 

And I think we can still put more complexity into account to make it more realistic. One thing is that we don't have a way to model the wind that can definitely affect the trajectory of the skier. Also it would be interesting to see the wind interact with the angle of the skies to the horizontal and the angle between the skies and how that interaction will affect trajectory. Another thing is the fact that the cross-sectional area is more simplified than actual cross-sectional area of the skier which will change as the angle of motion will change and will interact differently with the angle of skies to the horizontal or the angle between the skies. Therefore, there is still much to consider and improve the model to more accurately represent the realistic motion of a skier jump. 

