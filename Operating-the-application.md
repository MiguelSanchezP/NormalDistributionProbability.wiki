## Operating the application
### How is it used?
This is a very basic application, when you execute, it will show a menu that contains some options, to use one of those the only thing that need to be done is to type the number and press the enter key. After that the application will react according to what you decided. In some cases there will be another menu, where you can select between multiple options and in other ones, there will be some fields that must be completed, for example:
_Enter the value of the mean (μ):_
In an example like above you should enter the value and press enter:
_Enter the value of the mean (μ): 3.54_
After that the application will finish and print a solution to the problem introduced. By pressing four in the main menu, you get access to the settings, there you can change the value of the mean, the variance, and the standard deviation, in the same way as the explained above 
### Why I'm not getting the correct solution?
There are a few reasons of why the application would not work as expected:
1. The user is introducing the decimal values separated with a comma instead of with a dot (this is a typical error in Europe). For example:
_Enter the value of the mean (μ): 3 **,** 54_ --> this will cause an error and the the application will not proceed

2. The user isn't introducing a number on the menu option. For example:
_Your option: **A**_ --> this will cause another error.

3. A very high value is specified to the quantity of repetitions in the Taylor's Series sigma. For example:
_Specify a maximum value to the N on the error function: **1000**_ --> This one will not cause an error, but the computer will probably run out of power and block. That's because the series involve an N factorial, and the application cannot compute 1000! (1000x999x998x996x....x2x1).

4. There will be other exceptions. If this is the case, please let me know by mail to miguelsanchez1703@gmail.com.
