# Namespaces
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This allows for a seperation between communication channels => seperation of concerns  
- / is the defaullt, for everyone, it is io.sockets or just io  
- Each namespace emits a connection, that receives each Socket instance as a praram  
- call the of function on server-side to set up a custom namespace  
- you can also create rooms within namespaces that sockets can join or leave  
- use to or in to broadcast to a particulara room  
- you can also broadcast to individual sockets by id  
- you can use socket.io-redis or socket.io-emitter to send messages to sockets out of your context.  