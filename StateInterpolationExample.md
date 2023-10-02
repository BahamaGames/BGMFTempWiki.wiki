An example of using the [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session), and [StateInterpolation](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation) module in a more define context.
***

# Events
1. [Manager](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager)
	* [Room Start](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-room-start-event)
	* [Room End](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-room-end-event)
	* [UserEvent0](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-user-event-0)
	* [UserEvent1](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-user-event-1)
	* [Create](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-create-event)
	* [DrawGui](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#manager-draw-gui-event)
2. [Player](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#player)
	* [Create](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#player-create-event)
    * [UserEvent0](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolationExample#player-user-event-0)

# Manager
Create a object named `objStateInterpolationManagerDemo` and place the following events within it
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
		bgName: objPlayerStateInterpolationDemo, 
		bgIsPlayer: true, 
		hp: buffer_u8
	}
])
.defineInputs(function()
{
	right	= [buffer_bool, keyboard_check(vk_right)];
	left	= [buffer_bool, keyboard_check(vk_left)];
	up		= [buffer_bool, keyboard_check(vk_up)];
	down	= [buffer_bool, keyboard_check(vk_down)];
	shoot	= [buffer_bool, mouse_check_button(mb_left)];
	mouseX	= [buffer_f32, mouse_x];
	mouseY	= [buffer_f32, mouse_y];
})
```
***
## Manager User Event 1
```
if(socket.session.setOptions({connectionIsDirect: true, processServerInput: true}).isHost)
{
	socket
	.on("listening", function()
	{
		//Auto start the session once server starts
		si.finalize();
		session.start();
		bindPlayer(self, bg_instance_create_depth(0, 0, 0, objPlayerStateInterpolationDemo));
	})
	.listen(30000);
}
else {
	socket
	.on("ready", function()
	{
		//Auto start the session once connected to the server
		si.finalize();
		session.start();
		bindPlayer(self, bg_instance_create_depth(0, 0, 0, objPlayerStateInterpolationDemo));
	})
	.connect("127.0.0.1:30000");
}
```
***
## Manager Create Event
```gml
net	 = new Net(Session, StateInterpolation);

if(get_string("Enter y to create a server", "y") == "y")
{
	socket	= net.createServer();
	
	socket
	.on("connection", function(s)
	{
		s.on("close", function()
		{
			//If the player disconnects destroy their instance
			bg_instance_destroy(player);
		});
		
		//bind each connecting player socket to a player instance
		bindPlayer(s, bg_instance_create_depth(0, 0, 0, objPlayerStateInterpolationDemo));
	});
}
else socket = net.createConnection();

event_user(0);
event_user(1);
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
Create a object named `objPlayerStateInterpolationDemo` and place the following events within it.
## Player Create Event
```gml
hp = 100;
objStateInterpolationManagerDemo.socket.instanceInit(id, SI_INSTANCE_INIT_FLAGS.IS_PLAYER);
```
***
## Player User Event 0
```gml
if(bgHasProcessed()) exit;

if(!bgIsRemote)
{
	if(shoot)
	{
		var dir = point_direction(x, y, mouseX, mouseY);
		x += lengthdir_x(5, dir);// (right - left) * 5;
		y += lengthdir_y(5, dir);//(down - up) * 5
	}
}
else objStateInterpolationManagerDemo.socket.instanceLerp(id);

objStateInterpolationManagerDemo.socket.instanceUpdate(id);
```