While OpenIndy is running it is possible for a client to connect to OpenIndy via a TCP connection. A client which knows the IP and the port OpenIndy listens to it can send XML based requests to OpenIndy. Then OpenIndy itself will work off the requested tasks and will send a XML based response message back to the client. There are various possible request types and their corresponding XML formats which are presented here.

## Request types
For a list of possible request types look at the following table.

| request type | ID | description |
| :------------- | :------------- | :----------- |
| GetProject | 0 | Get the whole OpenIndy project |
| SetProject | 1 | Restore the given OpenIndy project |
| GetActiveFeature | 2 | Get the currently selected feature |
| SetActiveFeature | 3 | Set the active feature |
| GetActiveStation | 4 | Get the active station |
| SetActiveStation | 5 | Set the active station |
| GetActiveCoordinateSystem | 6 | Get the currently selected display coordinate system |
| SetActiveCoordinateSystem | 7 | Set the display coordinate system |
| Aim | 8 | Aim the active feature with the active sensor |
| Move | 9 | Move the active sensor by the given amount |
| Measure | 10 | Measure the active feature with the active sensor |
| StartWatchWindow | 11 | Start a watch window stream |
| StopWatchWindow | 12 | Stop the watch window stream |
| StartStakeOut | 13 | Start the stake out mode |
| StopStakeOut | 14 | Stop the stake out mode |
| GetNextGeometry | 15 | In stake out mode get the next geometry to measure |

## Request/Response format
All request and response messages are XML based. They all have the following format:
```xml
<OiRequest id="">
</OiRequest>
```
```xml
<OiResponse ref="" errorCode="">
</OiResponse>
```
Each request comes with an id that defines the request type (see the table above). The attribute "ref" of the response tag equals the id of the corresponding request. If the "errorCode" is "0" then no error occured. The XML formats for the request and response messages to the tasks of the table above are shown below.

#### GetProject
###### Request
```xml
<OiRequest id="0"/>
```
###### Response
Look [here](https://github.com/OpenIndy/OpenIndy/wiki/OpenIndy-XML-Schema-%28openIndyXML%29) for a description of the OpenIndy XML schema.

#### GetActiveFeature
###### Request
```xml
<OiRequest id="2"/>
```
###### Response
```xml
<OiResponse ref="2" errorCode="0">
    <activeFeature ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeFeature" tag represents the id of the active feature.

#### SetActiveFeature
###### Request
```xml
<OiRequest id="3">
    <activeFeature ref=""/>
</OiRequest>
```
The attribute "ref" of the "activeFeature" tag represents the id of the feature that shall be activated.
###### Response
```xml
<OiResponse ref="3" errorCode="0">
    <activeFeature ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeFeature" tag represents the id of the active feature.

#### GetActiveStation
###### Request
```xml
<OiRequest id="4"/>
```
###### Response
```xml
<OiResponse ref="4" errorCode="0">
    <activeStation ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeStation" tag represents the id of the active station.

#### SetActiveStation
###### Request
```xml
<OiRequest id="5">
    <activeStation ref=""/>
</OiRequest>
```
The attribute "ref" of the "activeStation" tag represents the id of the station that shall be activated.
###### Response
```xml
<OiResponse ref="5" errorCode="0">
    <activeStation ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeStation" tag represents the id of the active station.

#### GetActiveCoordinateSystem
###### Request
```xml
<OiRequest id="6"/>
```
###### Response
```xml
<OiResponse ref="6" errorCode="0">
    <activeCoordinateSystem ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeCoordinateSystem" tag represents the id of the active coordinate system.

#### SetActiveCoordinateSystem
###### Request
```xml
<OiRequest id="7">
    <activeCoordinateSystem ref=""/>
</OiRequest>
```
The attribute "ref" of the "activeCoordinateSystem" tag represents the id of the coordinate system that shall be activated.
###### Response
```xml
<OiResponse ref="7" errorCode="0">
    <activeCoordinateSystem ref=""/>
</OiResponse>
```
The attribute "ref" of the "activeCoordinateSystem" tag represents the id of the active coordinate system.

#### Measure
###### Request
```xml
<OiRequest id="10"/>
```
Cann be called to measure the active feature. Previously you have to set the active feature to the geometry you want to be measured.
###### Response
```xml
<OiResponse ref="10" errorCode="0"/>
```

#### StartWatchWindow
###### Request
```xml
<OiRequest id="11">
    <readingType type=""/> <!-- value between 0 and 6 -->
</OiRequest>
```
The attribute "type" of the "readingType" tag represents the type of reading (cartesian, polar etc.) that shall be returned. See the table below for a list of possible values for the attribute "type".

| reading type | description |
| :----------- | :---------- |
| 0 | Returns a distance value. |
| 1 | Returns cartesian coordinates (x, y, z). |
| 2 | Returns polar coordinates (azimuth, zenith, distance). |
| 3 | Returns azimuth and zenith. |
| 4 | Returns a temperature. |
| 5 | Returns a level measurement (RX, RY, RZ). |
| 6 | Returns cross and distance values. |
###### Response
The response message to a "StartWatchWindow" task is shown below.
```xml
<OiResponse ref="11" errorCode="0"/>
```
Until you call the "StopWatchWindow" task in regular intervals OpenIndy sends a message of the below format. Depending on the reading type that was requested one of the shown sub tags ("cartesian", "polar", etc.) will be included.
```xml
<OiResponse ref="11" errorCode="0">
    <geometry id="" name="" />
    <cartesian x="" y="" z=""/>
    <polar azimuth="" zenith="" d=""/>
    <distance d=""/>
    <direction r=""/>
    <temperature t=""/>
    <level RX="" RY="" RZ=""/>
</OiResponse>
```

#### StopWatchWindow
###### Request
```xml
<OiRequest id="12"/>
```
###### Response
```xml
<OiResponse ref="12" errorCode="0"/>
```

#### StartStakeOut
###### Request
```xml
<OiRequest id="13">
    <mode value=""/>
    <allGeometries value=""/>
    <groups>
        <group name=""/>
    </groups>
    <geometries>
        <geometry ref=""/>
    </geometries>
</OiRequest>
```
Starts a stake out task. Possible values for the attribute "value" of the tag "mode" are "sequence" and nearest", where only "nearest" is implemented in OpenIndy at the moment. Set the attribute "value" of the "allGeometries" tag to "1" if you want to include all geometries in the stake out, or "0" if only geometries of special groups or selected geometries shall be included. The tags "groups" and "geometries" are both optional. If only geometries of special feature groups shall be included in the stake out then you have to add their name.
###### Response
```xml
<OiResponse ref="13" errorCode="0">
    <stakeOutId id=""/>
</OiResponse>
```
The response to a "StartStakeOut" task is a unique id that identifies your stake out.

#### StopStakeOut
###### Request
```xml
<OiRequest id="14">
    <stakeOutId id=""/>
</OiRequest>
```
To stop a stake out you have to supply the corresponding stake out id.
###### Response
```xml
<OiResponse ref="14" errorCode="0"/>
```

#### GetNextGeometry
###### Request
```xml
<OiRequest id="15">
    <stakeOutId id=""/>
</OiRequest>
```
This task delivers the next geometry (which is the spatially closest one to the previous geometry)
###### Response
```xml
<OiResponse ref="15" errorCode="0">
    <geometry ref=""/>
</OiResponse>
```
The value "ref" of the "geometry" tag represents the id of the next geometry.

## Error codes
| error code | description |
| :------------- | :----------- |
| 0 | No error occured. |
| 1 | No, or wrong, xml format. |
| 2 | The request id does not exist. |
| 3 | There is no active feature. (e.g. measure) |
| 4 | There is no active station. |
| 5 | There is no active coordinate system. |
| 6 | The requested feature id does not exist. |
| 7 | No transformation parameters are available. (e.g. aim) |
| 8 | The task is already in process. (e.g. watch window) |
| 9 | There is no task that could be stopped. (e.g. watch window) |
| 10 | No sensor is available. (e.g. watch window) |
| 11 | The task id does not exist. (e.g. stake out) |
| 12 | Stake out is finished. |
| 13 | You cannot measure a nominal geometry. |
