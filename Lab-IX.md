# Purpose 

The purpose of this lab is to analyze the Mexico Earthquake of 1985 using Fourier Analysis to make some conclusions and make some recommendations to better prevent and mitigate losses seen in the Mexico City earthquake. 

# Earthquakes from 1984-1986

## Visualizing the data 

Through this [datafile](https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv) we were provided, we can see all the earthquakes (over 2.5 magnitudes) all around world between 1984 to 1986. When we plot it as seen below, we can see the general profile of all the earthquakes around the world. And we can see that the it doesn't look like a Monte Carlo simulation with random points. There are some parts of the world that have a lot more earthquakes than others. Earthquakes are usually concentrated around locations where tectonic plates crashing into each other like Pacific Ring of Fire, The Mid-Atlantic Rift and the clashing of the Indian and Eurasian plate. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/25bddff0-9e50-418f-b578-4e88f28ee708">
</p>

```python 
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
# your code here
plt.scatter(equakes['longitude'],equakes['latitude'],s=equakes['mag'])
plt.title("Earthquakes Around the World")
plt.xlabel("Longitude")
plt.ylabel("Latitude")
```

## Distribution of Magnitudes 

Now let's see how common a magnitude 8 earthquake is in 2 years. We'll first make a histogram with the bin size of 1 magntidue to visualize the distribution of the different magnitudes of earthquakes. As we can see, earthquakes of magnitude 8 are pretty rare. To be precise, between 1984 to 1986, earthquakes of magnitude 8 only made 0.01 percent of all earthquakes around the world over 2.5 magnitude. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc17cd02-11de-4aab-9a56-d97c3eb3bee2">
</p>

Code: 

```python 
# plot histogram of magnitudes
mybins=np.arange(2,9,0.5)
plt.hist(equakes['mag'],bins=mybins)
plt.yscale('log')
mask1= equakes['mag'] > 2.5
mask2= equakes['mag'] == 8
print(len(equakes['mag'][mask2])/len(equakes['mag'][mask1])*100)
plt.xlabel("Magnitude of Earthquake")
plt.ylabel("No of Earthquakes")
plt.title("Bar Graph of all Earthquakes from 1984 to 1986")
```

# Analyzing the Seismic Waves 

## Plotting the Time Series Data

Now using this [file](https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv) we were provided, we could get the acceleration, velocity and displacement done by the 1985 Mexico Earthquake. After loading in the file, we can graph the acceleration, velocity and displacement vs time graph of the earthquake. Looking at the wave, we can make a estimate of of the period of the earthquake. Between 50 to 75 seconds, I see about 10-12 oscillations, so that would mean an average time period of ~2 seconds. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/b21a3109-2d2c-4a44-8275-e718d515d25f">
</p>

Code: 

```python 
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.subplot(3,1,1)
plt.title("Acceleration vs time")
plt.plot(Mequakes['time'],Mequakes['accel'])
plt.subplot(3,1,2)
plt.title("Velocity vs Time")
plt.plot(Mequakes['time'],Mequakes['vel'])
plt.subplot(3,1,3)
plt.title("Displacement vs Time")
plt.plot(Mequakes['time'],Mequakes['displ'])
plt.tight_layout()
```

## Determining the Frequency Spectrum of the Seismic Data 

Now we'll put all the quantities graphs through a Fourier Transform to see what frequencies are the most prevalent in the earthquake. It leads to three very similar frequency spectrums. From the graph below, we can't really guess what is the peak frequency so we need to zoom in to look at the range where the frequencies are much prevalent. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/9d27cad3-5b42-4279-a959-50076dcf28b6">
</p>

When we zoom to the range between 0 to 1, we can see the ranges where frequency of acceleration, velocity and displacement are. The Frequency Range of Dispacement: ~0.05-0.6 Hz, therefore, the time period: 1.67-20 seconds. Frequency Range of Velocity: 0.3-0.6 Hz. Therefore, time period: 1.67-3.33 seconds. Frequency Range of Acceleration: 0.3-0.6 Hz. Therefore, time period: 1.67-3.33 seconds. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea012938-d897-497a-b6ec-99e23ff444f1">
</p>

Code: 

```python 
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize=(8,10))
plt.subplot(3,1,1)
plt.plot(freq,np.abs(Ya))
plt.title("Frequency Graph of Acceleration")
plt.xlim(0,1)
plt.subplot(3,1,2)
plt.plot(freq,np.abs(Yv))
plt.title("Frequency Graph of Velocity")
plt.xlim(0,1)
plt.subplot(3,1,3)
plt.plot(freq,np.abs(Yd))
plt.title("Frequency Graph of Displacement")
plt.xlim(0,1)
plt.tight_layout()

```
# Recommendations in Changes in Construction Practices 

The scaling relations between the resonant frequency / period and the no of stories of building is: 

$$f_0 = \frac{10}{N_{stories}}$$ 

OR 

$$T_0 = 0.1 N_{stories}$$ 

Therefore, I took the displacement range (0.005 to 0.6 Hz) and putting in the formula above, we get a range of values from 17 to 200 stories. Therefore, from the above result, it means any building above 17 stories will resonate with the earthquake frequency meaning, its oscillations will increase more and more until probably the building gets demolished. Therfore, to prevent and mitigate disasters, we need to make sure especially for building above 17 stories, that adequate earthquake measures are taken such as diagonal supports, strong foundations, base counterweights and there must be inspections that these measures are kept up to par over the years. 

