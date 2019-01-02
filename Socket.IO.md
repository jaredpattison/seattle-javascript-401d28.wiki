# Socket.IO 
A library that enables real-time, bidirectional and event-based communication between the browser and the server. It consists of:  
- a Node.js server  
- a Javascript client library for the browser (which can be also run from Node.js)  

The main idea behind Socket.IO is that you can send and receive any events you want, with any data you want  
Any objects that can be encoded as JSON will do, and binary data is supported too  
Socket.IO is NOT a WebSocket implementation  Although Socket.IO indeed uses WebSocket as a transport when possible, it adds some metadata to each packet:  
- the packet type, the namespace and the ack id when a message acknowledgement is needed  

A WebSocket client will not be able to successfully connect to a Socket.IO server, and a Socket.IO client will not be able to connect to a WebSocket server

Socket.IO is a JavaScript library for real-time web applications

A real-time application (RTA) is an application that functions within a period that the user senses as immediate or current  

Some examples of real-time applications are:
- Instant messengers 
- Push Notifications 
- Collaboration Applications
- Online Gaming  

ExpressJS makes it easy to define routes  

Sockets work based on events. There are some reserved events, which can be accessed using the socket object on the server side:
- Connect
- Message
- Disconnect
- Reconnect
- Ping
- Join
- Leave  

The client-side socket object also provides us with some reserved events, which are:
- Connect
- Connect_error
- Connect_timeout
- Reconnect
- etc.
