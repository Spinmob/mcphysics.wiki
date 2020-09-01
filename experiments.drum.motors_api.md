### Getting Started

`mcphysics.experiments.drum.motors_api` provides a scriptable interface for the Arduino in charge of moving the stepper motors in the drum experiments. To create an instance:

```Python
import mcphysics
m = mcphysics.experiments.drum.motors_api('COM5', shape='circle')
```

Note you must choose the correct COM port string, e.g. 'COM4', 'COM5', etc. To see what ports are available, you can call `mcphysics.experiments.drum.list_available_com_ports()`. Also, you can choose between 'circle' and 'square' for the shape, which will be used to avoid crashing the sensor into the walls clamping the plate.

Once you've created the instance, if you type `m.` the auto-completion will show what options are available; you can read about how they work with the built-in help function, but here are some brief descriptions of the most important for this lab:

* __home():__ This will run the radial motor and angular motors backwards (reducing radius and angle) until they hit their limit switches. Henceforth, the program will refer to this location as "zero steps" in both radius (variable name `r_steps`) and angle (`a_steps`). When you create an instance of `motors_api()` as above, this function is immediately called to prevent a "no knowledge" situation.
* __set_xy(), set_xy_steps():__ These allow you to set the (x,y) coordinates of the sensor in units of millimeters (`set_xy()`) and motor steps (`set_xy_steps()`). This will raise an exception if the position is not allowed.
* __set_ra(), set_ra_steps():__ These allow you to set the radius and angle (r,a) coordinates of the sensor head, in units of millimeters/degrees (set_ra()) and motor steps (set_ra_steps()). Note the angular motor nominally turns the arm by __one degree for every two steps__. This will also raise an exception if the position is not allowed.
* __get_xy(), get_xy_steps(), get_ra(), get_ra_steps():__ These provide access to the current location of the sensor head, as counted by the arduino.
* __is_safe_xy(), is_safe_xy_steps(), is_safe_ra(), is_safe_ra_steps():__ Returns True of the supplied coordinates are safe (won't crash into the wall). This relies on you having correctly set the `shape` parameter when creating the instance of `motors_api` above.
