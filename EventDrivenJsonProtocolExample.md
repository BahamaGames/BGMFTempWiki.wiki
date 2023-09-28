Create a event listener that processes json packets
```gml
function onEvent(data, socket)
{
    //data.type can either be 'json' or 'buffer', we're using json
    if(data.type == "json")
    {
        var 
        packet = data.payload,
        event  = asset_get_index(packet[$ "event"]);

        if(event != -1) event(packet[$ "payload"], socket);
    }
}
```
Create a event callback for onChat.
```gml
function onChat(payload, socket)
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
        event: "onChat",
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
        event: "onChat",
        payload: {message: "HelloWorld"}
    });
})
.connect();
```