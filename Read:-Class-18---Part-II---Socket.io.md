* WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection.
* The WebSocket protocol enables interaction between a web browser (or other client application) and a web server with lower overhead than half-duplex alternatives such as HTTP polling, facilitating real-time data transfer from and to the server.
* To establish a WebSocket connection, the client sends a WebSocket handshake request, for which the server returns a WebSocket handshake response, as shown in the example below.
* Socket.IO enables real-time bidirectional event-based communication.
* Use const io = require('socket.io')(http); to import socket.io and connect it to the http server.
* use io.on to listen for events to respond to.
* You can emit custom events with socket.emit. Socket is created with const socket = io();
* Broadcasting means sending a message to all connected clients. Broadcasting can be done at multiple levels. We can send the message to all the connected clients, to clients on a namespace and clients in a particular room. To broadcast an event to all the clients, we can use the io.sockets.emit method.
* Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.
* Within each namespace, you can also define arbitrary channels that sockets can join and leave. These channels are called rooms. Rooms are used to further-separate concerns. Rooms also share the same socket connection like namespaces. One thing to keep in mind while using rooms is that they can only be joined on the server side.
* Websocket provides the Connection over TCP while Socket.io is a library to abstract the WebSocket connections.
* WebSocket doesn’t have fallback options while Socket.io supports fallback.
* WebSocket is technology while Socket.io is a library for WebSockets.