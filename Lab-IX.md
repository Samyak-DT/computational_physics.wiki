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

Now let's see how common a magnitude 8 earthquake is in 2 years, 

# Analyzing the Seismic Waves 

## Plotting the Time Series Data 

## Determining the Frequency Spectrum of the Seismic Data 

# Recommendations in Changes in Construction Practices 