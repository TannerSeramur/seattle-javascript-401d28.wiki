# Sockets.io
## Back-end
### What are Web Sockets?
* Definition: WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection.
* `npm i socket.io` and/or `npm i socket.io-client`
* used to allow servers to communicate
* uses both http and TCP
* technically stateless but feels like it has state
* majority of chat applications use sockets
## Namespaces and Rooms
### What is a Namespace?
* Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.
* essentially means assigning different endpoints or paths
### What is a room?
* Within each namespace, you can also define arbitrary channels that sockets can join and leave. These channels are called rooms. Rooms are used to further-separate concerns
* you can also define arbitrary channels that sockets can `join` and `leave`

## Front-end
### in React:
* easily brought in with `npm i socket.io-client
* use `const io = require('socket.io')();`simeler to server in order to establish a connection. 
* uses events with emit and broadcast.emit to communicated between the client and the server


  