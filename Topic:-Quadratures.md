### Quadratures

Several device interfaces are equipped with an interface looking similar to this:

[quadratures.png](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/quadratures.png)

which provides the ability to estimate the "quadratures" of incoming time-domain data. We define our "X" and "Y" quadratures as normalized inner products

![X]

and

![Y]

where ![Vn] is the ![nth] data point, ![f] is the supplied frequency, and ![tn] is the time of the ![nth] data point. The factor in the denominator ensures that a signal of the form 

![Vg] 

containing an integer number of periods at ![f] will produce quadratures

![Xg]

and

![Yg]

allowing you to estimate the magnitude and phase of a single frequency component. We emphasize that it is important to ensure the data set contains an _integer number of periods_ at ![f], or this interpretation is no longer valid. 

[X]:   http://chart.apis.google.com/chart?cht=tx&chl=X=\frac{\sum_{n}V_{n}\cos(2\pi%20ft_{n})}{\sum_{n}\cos^{2}(2\pi%20ft_{n})}
[Y]:   http://chart.apis.google.com/chart?cht=tx&chl=Y=\frac{\sum_{n}V_{n}\sin(2\pi%20ft_{n})}{\sum_{n}\sin^{2}(2\pi%20ft_{n})}
[Vn]:  http://chart.apis.google.com/chart?cht=tx&chl=V_n
[nth]: http://chart.apis.google.com/chart?cht=tx&chl=n^{th}
[f]:   http://chart.apis.google.com/chart?cht=tx&chl=f
[tn]:  http://chart.apis.google.com/chart?cht=tx&chl=t_n
[Vg]: http://chart.apis.google.com/chart?cht=tx&chl=V_n=V_0\cos(2\pi%20ft_n%2B\phi_0)=V_0\cos(\phi_0)\cos(ft_n)-V_0\sin(\phi_0)\sin(ft_n)
[Xg]:  http://chart.apis.google.com/chart?cht=tx&chl=X=V_0\cos\phi_0
[Yg]:  http://chart.apis.google.com/chart?cht=tx&chl=Y=-V_0\sin\phi_0.

On the left, there are controls for performing a synchronized analog output (AO) and analog input (AI). One AO channel is assigned to driving a system with a sinusoid, and the other AO channel provides a synchronized rising-edge trigger pulse. Clicking "Go" will adjust the settings in the other tabs to perform this drive and demodulation process. Specifically it: 

 1. Chooses the closest frequency to that shown in the number box that is achievable (without a glitch) using an AO buffer size between "Output/Min_Buffer" and "Output/Max_Buffer". The number of samples used to generate this frequency will be indicated with the "AO Buffer" label above.
 2. Chooses the appropriate AI parameters to capture an integer number of cycles close to (but exceeding) the value in "Input/Measure" (similar to a lock-in time constant), plus "Input/Settle" (how long to let the system reach steady state after adjusting the output). The input buffer will not exceed "Input/Max_Buffer", however.
 3. Enables demodulation, clicks "Acquire" on the AI tab, then disables demodulation.

Stated briefly, it collects one demodulated data point.