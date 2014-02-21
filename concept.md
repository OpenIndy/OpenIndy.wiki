_"Metrology is the science of measurement. Metrology includes all theoretical and practical aspects of measurement. The word comes from Greek μέτρον (metron), "measure" + "λόγος" (logos), amongst others meaning "speech, oration, discourse, quote, study, calculation, reason". In Ancient Greek the term μετρολογία (metrologia) meant "theory of ratios"."_ [(wikipedia)](http://en.wikipedia.org/wiki/Metrology)


Requirements for OpenIndy:

* Controlling of 3D - Measurement Systems (laser tracker, tachymeter, etc)[(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Open data exchange format (openindyXML.xml)
* Various algorithms for fitting, construct and manipulte Geometry, [(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Algorithms for the measurement analysis are easy to add or change [(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Easy to use development framework for students 
* Easy to use GUI, which provides a deep insight into the measurement data.

### OpenIndy Architecture

![OpenIndy Architecture](https://raw.github.com/OpenIndy/docs/master/images/openIndyArchitecture.png)

OpenIndy is a typical desktop application. All functionality and sensor integration will be realized by [plugins](https://github.com/OpenIndy/OiPluginTemplate/wiki).
That way you can configure OpenIndy for your custom task pane. The backend is a SQLite database that stores the user-defined configuration. The collected and processed data are stored in a XML format ([openIndyXML](https://github.com/OpenIndy/OpenIndy/wiki/OpenIndy-XML-Schema-(openIndyXML))).

### feature and function

![feature and function](https://raw.github.com/OpenIndy/docs/master/images/functionConcept.png)

OpenIndy is [feature](https://github.com/OpenIndy/OpenIndy/wiki/feature) based. Every feature can be changed by [functions](https://github.com/OpenIndy/OpenIndy/wiki/function). For example, you can solve a geometry with a fit function, and then rotate the geometry using a transformation function. Each function generates a statistics object with information about the accuracy and passes it to the next Funktion. Thus, a consistent error propagation is possible.