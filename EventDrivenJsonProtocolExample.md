Create a event listener that processes json packets
```gml
function onEvent(data, socket)
{
    //data.type can either be 'json' or 'buffer', we're using json
    if(data.type == "json")
    {
        var 
        packet = data.payload,
        event  = global.events[$ packet[$ "event"]];

        if(event != undefined) event(packet[$ "payload"], socket);
    }
}
```
Create a struct that holds all event callbacks. in our case we added one named chat.
```gml
global.events[$ "chat"] = function(payload, socket)
{
    show_debug_message($"[{socket.displayName}] sent a message: {payload.message}");
    //can respond back to socket. suggest to incorporate jrpc spec.
}
```
***
Create the net interface
```gml
net = new Net();
```
***
Create a server, listening for client connections, sending a HelloWorld message using json packet that contains the chat event, to the socket.
```gml
server = net.createServer();
server
.on("data", onEvent)
.on("connection", function(s)
{    
    s.sendJson({
        event: "chat",
        payload: {message: "HelloWorld"}
    });
})
.listen();
```
***
Create a client, sending a HelloWorld message using json packet that contains the chat event, to the server.
```gml
client = net.createConnection();
client
.on("data", onEvent)
.on("ready", function()
{
    sendJson({
        event: "chat",
        payload: {message: "HelloWorld"}
    });
})
.connect();
```