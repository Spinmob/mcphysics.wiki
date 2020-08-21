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

Finally, notice that all the plotters are [DataboxPlot](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#databox-plotter) objects, meaning you can perform analysis on the fly and automatically save incoming data (red box). Similar to [mcphysics.instruments.sillyscope()](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()), the data is contained and processed in a [Data Processor](https://github.com/Spinmob/mcphysics/wiki/Topic:-Data-Processor) object, with the other tabs A1-B3 providing two additional analysis chains.

### Analog Out

The "Analog Output" tab includes a [Waveform Designer](https://github.com/Spinmob/mcphysics/wiki/Topic:-Waveform-Designer) object with some minor additions:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-ao.png)

First, to actually send the designed waveform to the outputs, push the "Send" button, and to stop the output, push "Stop". If "Auto" is checked, then changes you make to the waveform settings are automatically pushed to the output. The "Last Sent" tab shows the waveform that was last pushed to the output.

Note the ADALM2000 requires output buffer lengths to be integer multiples of 4.

### Quadratures

The "Quadratures" tab contains a [Quadratures](https://github.com/Spinmob/mcphysics/wiki/Topic:-Quadratures) object for estimating the quadratures of incoming data and performing frequency sweeps.

### Power Supplies

This tab provides control over the power supply outputs, allowing you to set the voltages and enable them individually.

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/adalm2000-power.png)

The plot shows the history of the internally measured values.



### Scripting

For scripting, you will find a similar structure to [Sillyscope](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()) under `a.tab_ai`, complete with `settings`, `button_acquire`, `plot_raw`, `A1`, etc. Other objects are nested under `a.waveform_designer` (analog out), `a.quadratures` (quadratures object), and `a.tab_power` (power supplies). All objects follow a similar naming convention to those of `sillyscope`. See [this section](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()#scripting) for examples.

