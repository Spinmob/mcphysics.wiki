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


### Scripting

For scripting, you will find a similar structure to [Sillyscope](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope()) under `a.tab_ai`, complete with `settings`, `button_acquire`, `plot_raw`, `A1`, etc. Other objects are nested under `a.tab_ao` (analog out), `a.tab_li` (lock-in), and `tab_power`. All objects follow a similar naming convention to those of `sillyscope`.

