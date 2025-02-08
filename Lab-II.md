## Purpose of the Lab: 

#### To learn about the different ways of plotting and visualizing formats in Python. We're using the matplotlib library especially the pyplot sub-library in order to make different kinds of data visualizations. 

### Reading in Data from a File and Plotting It 

```!wget``` is a Linux command (! is the indicator) we'll use to download a dataset and ```!ls``` to check the contents. We use ```np.loadtext``` in order to read it. The datafile we read about was the Hertzsprung-Russel diagram to categorize classes of stars. 

```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
# check out the contents of your current directory using
!ls
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]
```

Then, we used the matplotlib then in order to make a plot of all the stars, invert the axes and then label them and also label important parts of the graph.

```python 
# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp,mag,'b*',alpha=0.2)


# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel("Temperature(K)")
plt.ylabel("Magnitude")

# the sequence in the lower left is white dwarfs
# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(8000,14,"White Dwarfs")
# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000,0,"Giants")
```

This is the graph from the above code: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/e55f9d43-6162-41e1-a52c-ea210a4bce08" />
</p>

We also plot


### Polar Plot 

Polar Plot is a visualization that does mapping on the polar co-ordinates instead of the usual Cartesian co-ordinates. It can be useful when we're plotting for circular plots or trigonometric plots as seen below. ```fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})``` to set up a polar plot with other commands to set the ticks and other properties of the polar plot 

```python 
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0,2,200)
# create an array of angles, theta, that is 2*np.pi*r
theta=np.linspace(0,2*np.pi,200)

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```

With the resulting image looking like 

<p align="center">
  <img src="https://github.com/user-attachments/assets/3d7c4c08-2aac-480c-8268-7017f77a7c0b" />
</p>

### Displaying an Image 

We can also display an image using matplotlib. After loading an image in the same directory by uploading or using ```!wget``` we can use the image sub-library and ```image.imread``` in order to read the image and then ```plt.imshow``` to display the image as seen below: 

```python
# code to plot your image here
!wget https://www.envisionarchitects.com/files/5513/8550/6743/Shuyler_A_Exterior.jpg
myimage = image.imread("Shuyler_A_Exterior.jpg")
plt.imshow(myimage)
```

Showing us the following image: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/3497955a-dfbf-4f19-966f-fa2d207332b2" />
</p>

### Fitting a Straight Line to Data 

We can also do some calculations and find some properties and help us solve equations through the graph. In our example, we took data of frequency and voltage from .txt file which we used `np.loadtxt` to load the data. 

```python
# enter your code here
# first create a series of comments to describe what your code will do
'''
First we need to extract the data from the txtfile
Then we need to plot the best-fit line and find the slope and intercept
Then we can compare it to the equation above and then solve for Planck's Constant
and Work Function
'''
# then develop the code

from google.colab import files
uploaded = files.upload()
input=np.loadtxt("millikan.txt")
```

Then since we knew the equations that defined the variables ($V = \frac{h}{e}\nu - \phi$), which looks like a linear equation ($y=mx+c$) we used `np.polyfit` to find to slope and y-intercept. Then we used those values to find Planck's Constant(h) and the work function ($phi$). We also used those values to make a best-fit line for all the values in the graph and displayed it. 

```python
vel=input[:,0]
V=input[:,1]
e = 1.6E-19

c = np.polyfit(vel,V,1)
xline = np.linspace(min(vel),max(vel),100)
yline = np.polyval(c,xline)
plt.plot(xline,yline,'--')
plt.scatter(vel,V)

print(c)
print(f"The work function is {-c[1]} V")
print(f"The Planck's constant is {c[0]*e} m")
```

Output:  

<p align="center">
  <img src="https://github.com/user-attachments/assets/920f94de-6c55-42f7-ad7b-66f6336feb59" />
</p>

### Histogram of Data 

Matplotlib can also do other forms of data visualization than the linear plot and scatter plot of points and polar plots. Histogram is another popular to represent data that can be useful at looking distribution of values for one particular quantity. We use `plt.hist` to plot a distribution of random values from a Gaussian distribution in a histogram. 

```python 
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100000)
plt.hist(gauss_values, bins=100)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(x=np.average(gauss_values),ymin=0,ymax=1,color='red')
# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
plt.axvline(x=np.average(gauss_values)-np.std(gauss_values),ymin=0,ymax=1,color='yellow',ls="--")
# average - std
plt.axvline(x=np.average(gauss_values)+np.std(gauss_values),ymin=0,ymax=1,color='yellow',ls="--")
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
print("The average value goes to 0 whlie standard deviation goes to 1")
```
Output: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/7faf0235-6f5d-418d-9f77-f5a5a1a15f58" />
</p>

### Multipanel Plot 

Matplotlib also has various formatting for many graphs. By using `plt.subplot(nrow,ncol,nplot)` in order to keep multiple graphs in the same figure in order to show many different visualizations of related data at the same time. We used this feature of matplotlib in order to plot sin($\theta$), cos($\theta$), tan($\theta$), and all of them is 4 subplots in a 2x2 format. 

```python 
# Your code here
x=np.linspace(0,2*np.pi,100)
y1=np.sin(x)
y2=np.cos(x)
y3=np.tan(x)

plt.figure(figsize=(8,8))
plt.subplot(2,2,1)
plt.plot(x,y1)

plt.subplot(2,2,2)
plt.plot(x,y2)

plt.subplot(2,2,3)
plt.plot(x,y3)

plt.subplot(2,2,4)
plt.plot(x,y1)
plt.plot(x,y2)
plt.plot(x,y3)
```
Output: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/2eb9d4ea-771b-4b6f-ba95-436e00ebbde1" />
</p>

### 3D Plots 
matplotlib can also do 3-D visualization of data graphs. While not as used as the 2-D plots, it is still very useful for visualizing some forms of data. We used sin vs cos graph in 3-D space. 

```python 
= plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title("3-D plot")
```

Output: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/a41395d4-e43a-4870-a6f9-19b2a6370e73" />
</p>

### My Plot Example 

For my own examples of a data visualization in matplotlib, I chose the stem plot. It's data visualization where the graph plots vertical lines for each x position covered under the graph from 0 or user-defined baseline to y and places a marker. `plt.stem(xdata,ydata)` is the format for making a stem plot in matplotlib

```python 
#stem plot
x=np.linspace(-5,5,100)
y=np.exp(np.sin(x))
plt.stem(x,y)
```

Output: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/a21fee93-09b8-46f0-849d-48fab9fab2a9" />
</p>