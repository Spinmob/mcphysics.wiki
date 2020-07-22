`mcphysics.instruments.sillyscope()` provides a graphical user interface for the sillyscopes commonly found in our student (and research) labs, including (but not necessarily limited to) Rigol B, D, E, and Z series, as well as many Tektronix models. To create a sillyscope instance,

```Python
import mcphysics
s = mcphysics.instruments.sillyscope()
```

This should create a window that looks something like this:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/sillyscope.png)

If you have a VISA driver + pyvisa installed (see [Installation](https://github.com/Spinmob/mcphysics) instructions), all connected instruments will appear in the "VISA/Device" menu. Select the identifier associated with your scope and click the "Connect" button to connect. If it is successful, information about the device should appear at the top of the window. You may also select "Simulation" to test the scope interface without an actual scope connected. To collect data from the scope, select the relevant channels an click "Acquire". If it works, the data will be sent to the [Databox Plotter](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#databox-plotter) `s.plot_raw` in the "Raw" tab:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/sillyscope-acquire.png)

You can change how the program acquires data using the [Tree Dictionary](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#tree-dictionaries) `s.settings` on the left. To learn more about a given setting, select it and hover the mouse over it until a tip pops up.

Note all of the above (and more!) can also be achieved via a script or through the ipython console:

```Python
s.settings['VISA/Device'] = 'Simulation'
s.button_connect.click()
s.button_1.set_checked(True)
s.button_2.set_checked(True)
s.button_3.set_checked(True)
s.button_acquire.click()
```

Finally, `sillyscope()` by default comes with two chains of `Databox Processors`, starting with `s.A1` and `s.A2`. Every time new data is acquired, it is sent to the A1 and B1 tabs. The processors are disabled by default, but if you check the "Enabled" box, the selected processes will be performed in order. For example, if you wish to measure the power spectral densities (pay attention to the [Windowing Function](https://en.wikipedia.org/wiki/Window_function)!):

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/sillyscope-analysis.png)

This data is subsequently sent to the next `Databox Processor` in the chain, so the output of `s.A1` is sent to `s.A2`, the output of `s.A2` is sent to `s.A3`, and the same happens for the `s.B` chain.

You can read more about how these objects work [here]((https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)), but another very helpful functionality worth mentioning is "Autosave". Every time new data is sent to one of the plotters, it can be automatically written to a file. To enable this, press the `Auto` button:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/sillyscope-analysis.png)

This should bring up a dialog asking you where to save the file, and what name to give it. In the above, I chose my desktop folder and the file name "pants.txt". Now, every time the plotter receives new data, it will save as a text file to `/path/to/desktop/N pants.txt`, where N is the number in the box, which then increments. These files will contain all of the settings, and are in Spinmob's [databox](https://github.com/Spinmob/spinmob/wiki/2.-Data-Handling) format.

Enjoy!

