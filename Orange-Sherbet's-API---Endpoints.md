## Server Interaction
* ### {_server_ip_}:{_configured web port_}/command
    * This endpoint is used to interact directly with the server's console.


## Websocket Endpoints
> **These are used by the server to send live information to the Web UI.**
> _Due to this application using Socket-IO, Websocket endpoints will be emitted._
> 

* _**Live Console Update**_
    * This is emitted every time a new line is added to the server console.

***
_**Accurate as of release v0.1-alpha**_