## function overview
The Leica total station implemented in the default plugin supports the following functions. It is implemented via the geo com interface. Most functions only work with a motorized total station.

* measure
    * polar
    * cartesian
    * distance only
    * angle only
* move /aim (the toal station aims to the specified position (supports azimuth, zenith, distance and x,y,z)
* toggle sight
* prism tracking
* laser beam
* data stream (used for watchwindow)

## geo com manuals

The used geo com commands can be found in the following geo com manuals. [geo com manuals](https://github.com/OpenIndy/docs/tree/master/GeoCom%20manuals).

## implementation

The complete implementation is in the default plugin in the leica total station class.
You can find the [header file](https://github.com/OpenIndy/OpenIndy/blob/gui_enhancement/plugins/OiDefaultPlugin/sensors/tachymeter/LeicaGeoCom/p_leicatachymeter.h) and the [cpp file](https://github.com/OpenIndy/OpenIndy/blob/gui_enhancement/plugins/OiDefaultPlugin/sensors/tachymeter/LeicaGeoCom/p_leicatachymeter.cpp) on our github page.

## complete function calls and dependencies

Calling a function of the total station has some dependencies, that call some other functions in the background.
E.g. calling measure also checks if ATR should be used, activates it and executes the command, so that measure uses also the ATR. Same is for tracking and watchwindow.
To check all dependencies have a look at the function implementations.
