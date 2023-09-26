# Establishing a connection
### Net class
Create a net class to create sockets.
```gml
net = new Net();
```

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