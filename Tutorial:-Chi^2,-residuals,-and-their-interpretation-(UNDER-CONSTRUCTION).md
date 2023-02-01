# Overview

The following is a practical and empirical guide to least $\chi^2$ fitting. It is not meant to replace rigorous math derivations found in textbooks, rather it is meant to provide a playground for visually exploring 

 * the meaning of an error bar
 * how statistical fluctuations in acquired data points lead to statistical fluctuations in fit parameters
 * how fit parameters become correlated 
 * Studentized (normalized) residuals and the meaning of $\chi^2$ 

Once these concepts are explored, we discuss a few more realistic / complicated example fitting scenarios, building a basic python script for loading data, guessing fit parameters, and fitting multiple data sets.


# Basics

To begin, `import mcphysics` and then run the command `mcphysics.playground.fitting_statistics_demo()`.



BASICS
* Acquire fake data and fit. Explain "Studentized" residuals. Structure?
* Explain underlying fake data generator. 
  * Take some time to burn image of "random" into brain.
  * Take some time to burn image of "fluctuations = error bars" into brain.
  * This is what "perfect" looks like!
* Do fit parameters fluctuate? Does Chi^2? What is the meaning of "+/-" for all?
 * Will the error bar on $a$ change?
* Watch fit parameters stream in. See histograms.
* What is a "common" value of a? Will you ever see 1.1? How do we quantify this?
  * Same questions for chi^2
* Plot theory curve. Discuss integrating tails (Gaussian).
* Reduce steps to ~7, and show how non-Gaussian chi^2's distribution is. Reduce steps to 4, 3... What's the most common value of Chi^2?
  * Intuition: With just a few points, the chances that they ALL lie close to the fit line is quite high. Discuss DOF as pinning the line with 2, and the rest fluctuating (but shared).
  * Quantify "common" for chi^2: show plot_and_integrate_...

NEW TOPIC: Correlations and fitting for Physics instead of letters
* Suppose we wish to calculate the x-intercept: x = -b/a. 
  * How do we propagate uncertainty? Do this.
  * Show correlation: Will this affect the uncertainty? How?
  * Mention covariance, then switch the fit funtion to a*(x-b)

NEW TOPIC: Structure in residuals
* Shrink y_noise and assumed_ey to 0.02: Studentized residuals look different? Can't see what's going on without them!
* Add 0.01*sin(x) to "reality", and do a few individual runs. Can you identify an issue from this? 
* Run a bunch and look at histograms with theory. Is there an issue?
* Make it 0.02*sin(x). Same questions. sin(x). Same.
* Boost assumed_ey to 0.7. Is this a good fit? But Chi^2 is close to 1? Do point-to-point fluctuations equal the error bar? Train tracks.
* Kill oscillations and drop assumed_ey to 0.01. This is what "random but underestimated" looks like.