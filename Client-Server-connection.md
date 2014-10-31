While OpenIndy is running it is possible for a client to connect to OpenIndy via a TCP connection. A client which knows the IP and the port OpenIndy listens to it can send XML based requests to OpenIndy. Then OpenIndy itself will work off the requested tasks and will send a XML based response message back to the client. There are various possible request types and their corresponding XML formats which are presented here.

### Request types
For a list of possible request types look at the following table.
| request type | ID | description |
| :----------- | :-- | :----------- |
| test | 1 | tt |