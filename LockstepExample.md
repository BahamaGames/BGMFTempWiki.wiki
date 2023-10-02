An example of using the [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session), and [Lockstep](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep) module in a more define context.
***

# Events
1. [Manager](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager)
	* [Room Start](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager-room-start-event)
	* [Room End](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager-room-end-event)
	* [UserEvent0](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager-user-event-0)
	* [Create](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager-create-event)
	* [DrawGui](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#manager-draw-gui-event)
2. [Player](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#player)
	* [Create](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#player-create-event)
    * [UserEvent0](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#player-user-event-0)

# Manager
Create a object named `objLockstepManagerDemo` and place the following events within it
## Manager Room Start Event
```gml
bg_instance_pool_on_room_start();
```
***
## Manager Room End Event
```gml
bg_instance_pool_on_room_end();
```
***
## Manager User Event 0
```gml
socket
.session
.defineObjects([
	{
		bgName: objPlayerLockstepDemo, 
		bgIsPlayer: true,
	}
])
.defineInputs(function()
{
	right	= [buffer_bool, keyboard_check(vk_right)];
	left	= [buffer_bool, keyboard_check(vk_left)];
	up		= [buffer_bool, keyboard_check(vk_up)];
	down	= [buffer_bool, keyboard_check(vk_down)];
})
```
***
## Manager Create Event
```gml
net	 = new Net(Session, Lockstep);

if(get_string("play as server? ", "y") == "y")
{
	//set the socket as a server
	socket	= net.createServer();
	
	//init the socket adding shared config
	event_user(0);
	
	socket
	//upon sockets connects 
	.on("connection", function(s)
	{
		//bind their socket to a player instance
		bindPlayer(s, bg_instance_create_depth(0, 0, 1, objPlayerLockstepDemo));
		
		//if all players joined 
		if(socketsCount == backlog)
		{
			//finalize things
			lockstep.finalize();
			//then start the session
			session.start();	
		}
	})
	//when server successfully started create and bind player to server since the sserver is also a player
	.on("listening", function(){bindPlayer(self, bg_instance_create_depth(0, 0, 0, objPlayerLockstepDemo));})
	//attempt to listen on a port
	.listen({port: real(get_string("Enter port to listen on", "30000")), backlog: real(get_string("Enter how many players can join including server", "2"))})
}
else {
	//set the socket as a client
	socket = net.createConnection();

	//init the socket adding shared config
	event_user(0);
	
	socket
	.on("connection", function(s)
	{
		//upon joining the server bind sockets to a player object. we'll set the depth accordingly(not needed)
		bindPlayer(s, bg_instance_create_depth(0, 0, s.isHost, objPlayerLockstepDemo));
	})
	//called after the connect and initial connection event
	.on("ready", function()
	{
		//we'll create our player instance last
		bindPlayer(self, bg_instance_create_depth(0, 0, 1, objPlayerLockstepDemo));
		//then finialize, and wait for the server to start the session
		lockstep.finalize();
	})
	//attempt to connect to the server
	.connect({path: get_string("Enter server address to connect to", "127.0.0.1:30000")})
}
```
***

## Manager Draw GUI Event
```gml
with(socket)
{
	net.logger
	.drawText($"Fps {fps}", 0, 0, 0)
	.drawText($"Local frame: {session.localFrame}")
	.drawText($"Real frame: {session.realFrame}")
	.drawText($"Connections: {socketsCount} / {backlog}")
	.drawText("", 0, undefined, 0);
		
	forEachSocket(function(prototype_)
	{
		prototype_
		.drawText("")
		.drawText($"Id: {uuid}")
		.drawText($"displayName: {displayName}")
		.drawText($"bytesRead: {bytesRead}")
		.drawText($"bytesWritten: {bytesWritten}")
		.drawText($"Ping: {ping}")
	}, net.logger);
}
```
***
## Player
Create a object named `objPlayerLockstepDemo` and place the following events within it.
## Player Create Event
```gml
objLockstepManagerDemo.socket.instanceInit(id);
```
***
## Player User Event 0
```gml
x += (right - left) * 5;
y += (down - up) * 5; 
```