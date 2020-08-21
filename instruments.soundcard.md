### Getting Started

`mcphysics.instruments.soundcard()` provides a scriptable graphical user interface for any soundcards connected to your system. To create an instance,

```Python
import mcphysics
sc = mcphysics.instruments.soundcard()
```

This should pop up a window that looks something like this (with `spinmob.settings['dark_theme_qt']=True`):

![soundcard.png](https://raw.githubusercontent.com/Spinmob/mcphysics/master/screenshots/soundcard.png)

Along the top you will can choose the input and output devices and sampling rates. These lists are populated from the operating system, and not all combinations are allowed, so pay attention to the console output for errors. Once you find the right devices, you can press "Record" to collect data ("Input" tab), "Play" to send a waveform to the output ("Output" tab), and "Record+Play" to do both simultaneously. 

### Tabs

The following tabs are included in `soundcard()`:

 * "Input" (`sc.tab_in`): This is very similar to that of [sillyscope](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope) or [adalm2000](https://github.com/Spinmob/mcphysics/wiki/instruments.sillyscope), comprising
    * `sc.tab_in.settings`: input settings and trigger options on the left
    * `sc.data_processor`: a [data_processor](https://github.com/Spinmob/mcphysics/wiki/Topic:-Data-Processor) (`sc.data_processor`) object for manipulating incoming data on the right.

 * "Output" (`sc.tab_out`): [Waveform Designer](https://github.com/Spinmob/mcphysics/wiki/Topic:-Waveform-Designer) (`sc.waveform_designer`) object for creating output waveforms.

 * "Quadratures" (`sc.tab_quad`): [Quadratures](https://github.com/Spinmob/mcphysics/wiki/Topic:-Quadratures) object (`sc.quadratures`) for measuring quadratures and performing frequency sweeps.