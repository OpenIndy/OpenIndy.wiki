While OpenIndy is running it is possible for a client to connect to OpenIndy via a TCP connection. A client which knows the IP and the port OpenIndy listens to it can send XML based requests to OpenIndy. Then OpenIndy itself will work off the requested tasks and will send a XML based response message back to the client. There are various possible request types and their corresponding XML formats which are presented here.

### Request types
For a list of possible request types look at the following table.
| request type | ID | description |
| :----------- | :-- | :----------- |
| fit function  | If overdetermination is present, fit functions have the purpose to calculate the adjusted parameters of a geometry by using observations. So for example a fit function can calculate the center of n xyz-observations. |
| construct function | Construct functions are used to calculate geometries by using other geometries. For example the intersection of a line and a plane results in a new point. |
| geodetic function | Geodetic functions are intended to calculate special geodetic tasks like spatial intersection etc.. |
| object transformation | In contrast to fit- and construct functions, object transformations do not define a geometry, but change a previously defined one. A point which has been fit before can for instance be moved along a line by a certain amount. |
| system transformation | System transformations are used to calculate the parameters of a transformation from one coordinate system to another one. |