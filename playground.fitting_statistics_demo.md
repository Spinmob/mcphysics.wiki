### Getting Started

`mcphysics.playground.fitting_statistics_demo` provides a graphical user interface that simulates the acquisition and fitting of data having Gaussian-distributed error bars. With this, you can specify the source data's underlying "reality" function, the magnitude of the measurement noise, and the number of points. You can also specify your fit function and parameters, and the assumed error bars. It can run many "identical" acquisition / fit cycles, collecting the results and sending them to a histogram / correlation map.

```Python
import mcphysics
sc = mcphysics.playground.fitting_statistics_demo()
```

More to come...