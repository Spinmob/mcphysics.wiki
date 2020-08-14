### Getting Started

`mcphysics.instruments.auber_syl53x2p()` provides a scriptable graphical user interface for the Auber SYL-53X2P. To create an instance,

```Python
import mcphysics
my_auber = mcphysics.instruments.auber_syl53x2p()
```

This should pop up a window that looks something like this:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/auber_syl53x2p.png)

Along the top you can choose the appropriate COM port (or 'Simulation' to test the software without a device), the device's address (a number between 0-255 that must match the device's internal settings), the baud rate (must also match the device's internal settings), and the timeout (how long to wait for a response before giving up). For these devices, the manual states this timeout should be at least 300 ms. Click `Connect`, the "Stream" tab should become usable, it will ask the instrument for its setpoint (updating the control), and then it will start streaming data from the devices every second or so:

![](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/auber_syl53x2p-streaming.png)

You're then free to change the setpoint and watch the device respond, save / load the shown data, or [change how the Databox Plotter shows the data](https://github.com/Spinmob/spinmob/wiki/6.-Easy-GUI-Generator-(egg)#on-the-fly-analysis). Note that every time it queries the instrument for the temperature, it also queries the setpoint and power, then updates the setpoint value in the number box.

It is usually a very good idea to dump the data to a log file. To do so, push the `Dump Data` button; this will pop up a dialog asking you for an output file path, then write all the currently stored data (plus some header information, including whatever is in the "Note" box), and then start appending to that file at each step. The output format of the dump file is comma delimited (csv).

