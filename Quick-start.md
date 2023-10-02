# Establishing a connection
### Net
Create a net class to create sockets.
```gml
net = new Net();
```
***
### Server
Create a server that listens on port ```30000``` outputing log messages depending on a socket connection.
```gml
socket	= net.createServer();

socket
.on("connection", function(s)
{
    net.log($"A new client has connected with the name {s.displayName}");
    s.on("close", function(){net.log($"{uuid} has disconnected");});
})
.listen(30000, function(){net.log($"Server listening on port {port}");});
```
***
### Client
Create a client that will attempt to connect to local server at port ```30000``` outputting log messages if connection is successful. We'll also re attempt connection if the connection either closed, or was unsuccessful.
```gml
socket = net.createConnection();

socket
.on("close", function(){connect("127.0.0.1:30000"})
.on("connect", function(){net.log("Connected to server successfully"});
.on("connection", function(s){net.log($"{s.displayName} has joined the server");});
.on("ready", function(){net.log($"Im ready to send stuff to server {sockets[0].displayName}");});
.connect("127.0.0.1:30000");
```
***
# Sending packets
Host or Server socket is always indexed 0. We use a boolean ```isHost``` 0 or 1 to select appropriate index.
```gml
var
socket_ = socket.sockets[socket.isHost];
buffer = buffer_create(1, buffer_fixed, 0);

buffer_write(buffer, buffer_u8, 0);
```

Send a json packet to the socket.
```gml
socket_.sendJson({text: "Test message"});
```
Server broadcasting a json packet to all sockets.
```gml
socket.broadcastJson({text: "Test message"});
```
Send a binary packet to the socket.
```gml
socket_.sendBuffer(buffer);
```
Server broadcasting a buffer packet to all sockets.
```gml
socket.broadcastBuffer(buffer);
```
***
# Reading packets
Read all packets. ```payload``` is a struct with {type: "json" | "buffer", payload: data}
```gml
socket.on("data", function(payload, socket){net.log($"{socket.displayName} sent {payload}");})
```

Read packets from a specific socket
```gml
var socket_ = socket.sockets[socket.isHost];
socket_
.on("json", function(payload){net.log($"{displayName} sent {payload}");})
.on("buffer", function(payload){net.log($"{displayName} sent {payload}");})
```
***