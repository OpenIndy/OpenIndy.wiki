_"Metrology is the science of measurement. Metrology includes all theoretical and practical aspects of measurement. The word comes from Greek μέτρον (metron), "measure" + "λόγος" (logos), amongst others meaning "speech, oration, discourse, quote, study, calculation, reason". In Ancient Greek the term μετρολογία (metrologia) meant "theory of ratios"."_ [(wikipedia)](http://en.wikipedia.org/wiki/Metrology)


Requirements for OpenIndy:

* Controlling of 3D - Measurement Systems (laser tracker, tachymeter, etc)[(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Open data exchange format (openindyXML.xml)
* Various algorithms to fit, construct and manipulate geometries [(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Algorithms for the measurement analysis are easy to add or change [(plugins)](https://github.com/OpenIndy/OiPluginTemplate/wiki)
* Easy to use development framework for students 
* Easy to use GUI, which provides a deep insight into the measurement data.

### OpenIndy Architecture

![OpenIndy Architecture](https://raw.github.com/OpenIndy/docs/master/images/openIndyArchitecture.png)

OpenIndy is a typical desktop application. All functionality and sensor integration will be realized by [plugins](https://github.com/OpenIndy/OiPluginTemplate/wiki).
That way you can configure OpenIndy for your custom task pane. The backend is a SQLite database that stores the user-defined configuration. The collected and processed data are stored in a XML format ([openIndyXML](https://github.com/OpenIndy/OpenIndy/wiki/OpenIndy-XML-Schema-(openIndyXML))).

![OpenIndy class diagram](https://raw.github.com/OpenIndy/docs/master/images/classDiagramSimple.png)

OpenIndy has three major object groups:

 * [Sensor](https://github.com/OpenIndy/OpenIndy/wiki/sensor)
 * [Feature](https://github.com/OpenIndy/OpenIndy/wiki/feature)
 * [Function](https://github.com/OpenIndy/OpenIndy/wiki/function)

A sensor generates readings. A reading is an original measurement value of the sensor. For example a polar reading is described by two angles and a distance. If possible the reading will be transformed to an observation. An observation is a 3D coordinate that knows the reading from which it was generated. Each observation can belong to one or more geometries and can be changed by system tranformations.

A feature is anything which can be manipulated by functions. OpenIndy uses features to describe all elements in an abstract way that you need to solve your task. For example you want to measure a pipeline. So you will need the feature cylinder (geometry) to reconstruct the pipeline. In addition to the feature, you need a function(fit or construct) that solves the cylinder.


### feature and function

![feature and function](https://raw.github.com/OpenIndy/docs/master/images/functionConcept.png)

OpenIndy is [feature](https://github.com/OpenIndy/OpenIndy/wiki/feature) based. Every feature can be changed by [functions](https://github.com/OpenIndy/OpenIndy/wiki/function). For example, you can solve a geometry with a fit function, and then rotate the geometry using a transformation function. Each function generates a statistics object with information about the accuracy and passes it to the next function. Thus, a consistent error propagation is possible.