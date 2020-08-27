### Getting Started

`mcphysics.experiments.alpha_arduino` provides a scriptable graphical user interface for the specific Arduinos connected to the alpha decay experiments. To create an instance:

```Python
import mcphysics
a = mcphysics.experiments.alpha_arduino()
```

This should pop up a window that looks something like this:

![alpha_arduino.png](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/alpha_arduino.png)

If the Arduino is connected to the computer, it should appear in the "Port" combo box. We have configured them to communicate over this port with a baud rate of 9600. Make sure this matches and click "Connect". The lower part of the window will enable, and it will start streaming the state of the valves, pressure gauges, and bias:

![alpha_arduino_connected.png](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/alpha_arduino_connected.png)