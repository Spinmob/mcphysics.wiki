### Getting Started

`mcphysics.instruments.adalm2000()` is a graphical user interface for the the [ADALM2000](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/adalm2000.html), in particular providing access to the analog inputs, analog outputs, and power supplies. To create an `adaml2000` instance,

```Python
import mcphysics
a = mcphysics.instruments.adalm2000()
```

This should pop up a window:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000.png)

If everything is installed correctly, all present ADALM2000's will appear in the upper left combo box (along with a "simulation" mode for testing the software without a device). Select one an click "Connect". If it is working properly, the device's serial number will appear next to the "Connect" button, and the tabs below will be enabled.

### Analog In

The "Analog In" ("AI") tab behaves almost identically to the [Sillyscope](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()) (read that section for more information), except that it has different settings on the left, similarly documented via tool tips. As with `sillyscope`, pressing "Acquire" should collect, plot, and process a data set, as shown below.

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-ai.png)

On each plot, you will notice a horizontal cursor to set the trigger level for each channel, and a vertical cursor to set the trigger delay. The trigger event will always define time _t_=0. The trigger delay can be as large as you want in the positive direction, but the onboard memory imposes an 8192-sample upper bound on the size of a negative delay. If you're not sure where to put the trigger level, set the triggering channel to "Immediate" as indicated. You can also choose "Analog" conditions (e.g. "Rising" edge), "External" conditions (using the "TI" port), "Digital" conditions, or some combination of these. Most people I know stick to "Analog" and either "Rising" or "Falling".

Finally, notice that all the plotters are [DataboxPlot](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#databox-plotter) objects, meaning you can perform analysis on the fly and automatically save incoming data (red box). Similar to [mcphysics.instruments.sillyscope()](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()), the data is contained and processed in a [data_processor](https://github.com/Spinmob/mcphysics/wiki/Topic:-Data-Processor) object, with the other tabs A1-B3 providing two additional analysis chains.

### Analog Out

The "Analog Output" tab includes controls for designing and sending waveforms to the ADALM2000:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-ao.png)

The parameters controlling the waveforms for both channels reside on the left. As you adjust these, the waveforms in the "AO Waveform Designer" tab will update. To actually send the waveform to the output buffer, click the "Send" button. To always automatically send the waveform, check the "Auto" box. To stop (and zero) the output, click "Stop".

Note one of the waveform options is "Custom". Selecting this will not change the existing waveform, but in this mode, you can directly write an arbitrary waveform to the [DataboxPlot](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#databox-plotter) object `a.tab_ao.plot_design`, by supplying your own matched-length arrays to columns 't1' and 'V1' and / or 't2' and 'V2'.


### Lock-In

The "Lock-In" tab provides demodulation and output control to simulate some of the functionality of a lock-in detector:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-li.png)

First, if "Enable Demodulation" is checked, every data set coming from the "Analog In" tab will be demodulated at the shown frequency, producing an "X" and "Y" quadrature (a single number for each data set) by taking the (integral) inner product with cosine and sine, respectively. Specifically, the quadratures are defined as

![X]

and

![Y]

where ![Vn] is the ![nth] voltage in the data set, ![f] is the supplied frequency, and ![tn] is the time of the ![nth] data point. The denominator normalizes the result so that, if you ensure the data contains an integer number of periods at ![f], a signal of the form 

![Vg] 

will produce quadratures

![Xg]

and

![Yg]

This allows you to extract an estimate of the magnitude and phase of a specific frequency component. Note there is no guarantee that the data set contains an integer number of wavelengths, so be careful interpreting a "manual" demodulation.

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

If you find your input buffer maxed out, you should worry that (a) you are not collecting as much data as you hoped to and (b) your data set is not an integer number of wavelengths long. You can troubleshoot by looking at the time-domain data in the "Analog In" tab.

Finally, under the "Sweep" heading, there are settings for making many of these measurements while stepping the frequency over a specified range. Clicking "Sweep" will start this process.

Note you can pop the tabs out with the "x" buttons to watch these processes in parallel. Closing the popped out tabs will place them back in the original position.


### Power Supplies

This tab provides control over the power supply outputs, allowing you to set the voltages and enable them individually.

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-power.png)

The plot shows the history of the internally measured values.



### Scripting

For scripting, you will find a similar structure to [Sillyscope](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()) under `a.tab_ai`, complete with `settings`, `button_acquire`, `plot_raw`, `A1`, etc. Other objects are nested under `a.tab_ao` (analog out), `a.tab_li` (lock-in), and `a.tab_power` (power supplies). All objects follow a similar naming convention to those of `sillyscope`. See [this section](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()#scripting) for examples.

