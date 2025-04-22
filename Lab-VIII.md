# Purpose 

The purpose of the today's lab is to explore Fourier transforms and to gain some intuitions about it 

# Summing cosine functions 

Fourier Transforms is used to approximate any functions with the summation of cosine and sine function. But before we dive deep into the Fourier Transforms, we need to make a more chaotic signal. This can be quickly done by summing up cosine wave of different amplitudes with different periods. 

The general cosine wave in physics is 

$$ f(t) = A cos(\omega t + \phi)$$ 

where, 

A = amplitude of the cosine wave (highest/lowest point in the wave) 

$\omega$ = angular frequency of the wave 

$\phi$ = phase of the cosine wave 

Therefore, we made an irregular wave by combining three cosine function. We kept the amplitudes, angular and phase shifts as [0.5,1,0.75] , [$/pi$, $/2pi$ , $4 /pi$], and [ $\frac{\pi}{2}$ , $\pi$, $3 \frac{3 \pi}{2}$ ] respectively. As we can see below, combining the results (function/y-values) results in a pretty irregular function 

<p align="center">
<img src="https://github.com/user-attachments/assets/f7120ebb-9dfe-4692-afef-e56667119fc0">
<br></br>
Combined wave of three cosine waves
</p>

Code: 

```python 
# use linspace to set up time array called t
t=np.linspace(0,4,100)
# set up the three cosine curves
As=[0.5,1,0.75]
phis=[np.pi/2,np.pi,3*np.pi/2]
omegas=[np.pi,2*np.pi,4*np.pi]
C=[]
for A, phi, omega in zip(As,phis,omegas):
  C.append(A*np.cos(omega*t + phi))

# create your graph here
sumwave=C[0]+C[1]+C[2]
plt.plot(t,C[0]+C[1]+C[2])
```

# Computing the Fourier Transform 

Now we'll use Fourier Transforms in order to transform the irregular wave from the time-based wave into a frequency-based wave. Fortunately the `numpy` library that we use regularly also has functions that we can use to do the fourier transforms. We'll use `numpy.fft.rfft` in order to do get the amplitudes of fourier transforms from the output/function value.  

As we see below in the image, this Fourier transform looks different from the image above. We can see three peaks. That is related to the frequency or the time periods of the different cosine waves we fed into that made the combined wave. Those appear as the peaks in the this frequency spectrum. Meanwhile, the height of the peaks represents the intensity of that particular frequency wave in the combined wave. The higher peak is, the more the wave is influencing in the combining wave. 

## Inverse Fourier Transform 

Just like Fourier Transforms, there is inverse fourier transforms that can turn back the frequency graphs back into the combined original time-based waves. And just like `np.fft.rfft`, there's `np.fft.irfft` that does a inverse Fourier transforms. And then you get back the original combined wave. 

<p align="center">
<img src="https://github.com/user-attachments/assets/6e779f7c-0658-4f48-86bc-2e61cb6d87de">
</p>

Code: 

```python 
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.plot(t,Yinv,label="Inverse Function")
# overplot sumwave vs t using a dashed line
plt.plot(t,sumwave,"--",label="Original Function")
plt.legend()
```

Now let's us take a realistic dataset and do the Fourier Transform on that dataset. 

# Analyzing Periodicity in Sunspots 

We are taking in data of sunspots over time and do the Fourier Transforms on that to see some results. Even from the graph below, we can make a rough estimate on the period of sunspots. I counted about 11 peaks between 500 to 2000 months. So $\frac{11}{1500} would be time period of 7.33E-3. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/3bd8e44d-1fe3-458a-8d9d-263147c58645">
</p>

Code: 

```python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
# code to read in file
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt('sunspots.txt',unpack=True)
# make your graph here
plt.plot(month,nspots)
```

When we take in the Fourier Transforms, we get the frequency graph and as we can see there's a lot more noise in the graph as this is more chaotic system that the Fourier transforms to model it. When you zoom in to the graph you can see the peak frequency to have ~130 frequency, therefore the time period would be $\frac{1}{130}$ = 7.69E-3 which is close to the estimate. Also the frequency is 136 months which is 11.3 years which is around the frequency of sunspots. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/2cdafad8-9c27-4d79-aabc-8dca56d6b850">
</p>

Code: 

```python 
# run np.fft.rfft on nspots
Y = np.fft.rfft(nspots)
# copy code from part 2 to convert the output of np.fft.rfft to power
# calculate the corresponding frequencies using np.fft.rfftfreq
# calculate the period corresponding to each frequency
# plot the power versus period, rather than versus frequency
n=len(month)
dt=month[1]-month[0]
freq=np.fft.rfftfreq(n,dt)
power=np.abs(Y)
plt.plot(1/freq,power)
```

# Building a square wave from cosine functions

Fourier Transforms can be used to model any functions. Here we are trying to model a square waves as a sum of many sin functions with each consecutive sin function having smaller amplitudes but higher frequency. The sum of all them looks like a square wave. 

<p align="center">
<img src="https://github.com/user-attachments/assets/0dfd57dc-bbb1-4ea4-8534-a98247e110d0">
<br></br>
Combination of sin waves making a square wave
</p>
Code: 

```python 
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0,T,50)
# try adding 50 sine functions together
sumwave = a0*np.sin(w0*T)
# let the frequency increase each time, and
freq=np.arange(1,100,2)*w0
# let the amplitude decrease as the frequency increases
amp=1/np.arange(1,100,2)

for i in range(len(amp)):
  # compute a new sine function
  newsine=(amp[i])*np.sin(freq[i]*t)
  # plot the sine versus time
  plt.plot(t,newsine)
  # add the new function to the sum
  sumwave+=newsine
# plot the sumwave vs time
plt.plot(t,sumwave)
```

# Analyzing Sound of Musical Instruments 

Now we'll look at the different musical instruments and how the Fourier Transforms of different instruments playing the same note looks like. First of all, we need to get the data of both instruments and then graph them onto the graphs. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/6e955c0b-4d66-4937-a530-e7ec2d343442">
</p>

Code: 

```python 
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano=np.loadtxt('piano.txt',unpack=True)
trumpet=np.loadtxt('trumpet.txt',unpack=True)

# plot the waveforms
plt.subplot(2,1,1)
plt.plot(piano)
plt.title("Waveforms of Piano")
plt.subplot(2,1,2)
plt.plot(trumpet)
plt.title("Waveforms of Trumpet")
plt.tight_layout()
```

Taking out the Fourier Transforms of both waveforms, leads to pretty different looking waves. The frequency graph of the piano has much less noise than the frequency graph of trumpet which makes sense as piano is strings making a sound, while trumpet has a human mouth blowing air into the instrument. Both of them have the same highest peaks which when calculated leads to C4 Note at 264 Hz. This is within the audible range between 20Hz-20,000Hz. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/767e93b4-052a-495b-a433-e1be724499cb">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/62601187-6e4c-4561-a243-93ed4c35e2c0">
</p>

Code: 

```python 
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano=np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano=np.abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet=np.fft.rfft(trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet=np.abs(Ytrumpet)

# calculate the time array
timearr=np.arange(len(piano))/44100
# calculate dt
dt=timearr[1]-timearr[0]
# convert the output from rfft to a frequency spectrum
n = len(timearr)
freq=np.fft.rfftfreq(n,d = dt)

# plot power vs frequency for piano
plt.plot(freq,Ppiano)
plt.title("Frequency Graph of Piano")
#plt.xlim(0,5000)
plt.show()
# plot power vs frequency for trumpet
plt.plot(freq,Ptrumpet)
plt.title("Frequency Graph of Trumpet")

```

