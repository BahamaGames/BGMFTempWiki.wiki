### About
Session module builds upon the net module allowing you to create sessions, and introduces the core functionality to grouping, instance sync methods.

### Prerequisite Modules
* Net

### Documentation
* [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#events)
	1. [Core](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#core)
		* ["starting"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononstarting)
		* ["preStart"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononprestart)
		* ["started"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononstarted)
		* ["stopping"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononstopping)
		* ["preStop"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononpreStop)
		* ["stopped"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiononstopped)
	
	2. [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#socket)
		* ["ready"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#socketsessiononready)
		* ["finish"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#socketsessiononfinish)
* [Options](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#options)
* [Methods](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#methods)
	1. [Basics](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#basics)
		* [.ready([status])](https://github.com/BahamaGames/BGMFTempWiki/wiki/session#sessionreadystatus)
		* [.everyoneIsReady()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessioneveryoneisready)
		* [.start([timer], [callback])](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionstarttimer-callback)
		* [.stop([timer], [callback])](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionstoptimer-callback)
		* [.defineObjects(objects)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiondefineobjectsobjects)
		* [.defineInputs(callback)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiondefineinputscallback)
		* [.setPlayerObject(obj)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionsetplayerobjectobj)
		* [.bindPlayer(socket, id)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#bindplayersocket-id)
		* [.unbindPlayer(socket)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#unbindplayersocket)
		* [.forEachInstance(obj)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#foreachinstanceobj-callback-arg)
		* [.setOptions(opts)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionsetoptionsopts)

&nbsp;

# Events
## Core
### session.on("starting")

Triggers when the session has been requested to start
		
| Argument | Type | Description |
| --- | --- | --- |
| timer | real | Time it takes in seconds before the session starts |
		
**Example:**
```gml
session.on("starting", function(t){show_debug_message($"Session starting in {t} secs");};
```
This assigns a callback function to the session `"starting"` event, displaying a message once it's triggered.

### session.on("preStart")

Triggers when the session is just about to start
		
**Example:**
```gml
session.on("preStart", function(t){show_debug_message("Session about to start");};
```
This assigns a callback function to the session `"preStart"` event, displaying a message once it's triggered.

### session.on("started")

Triggers when the session has started
		
**Example:**
```gml
session.on("started", function(t){show_debug_message("Session started");};
```
This assigns a callback function to the session `"started"` event, displaying a message once it's triggered.

### session.on("stopping")

Triggers when the session has been requested to stop
		
| Argument | Type | Description |
| --- | --- | --- |
| timer | real | Time it takes in seconds before the session stops |
		
**Example:**
```gml
session.on("stopping", function(t){show_debug_message($"Session stopping in {t} secs");};
```
This assigns a callback function to the session `"stopping"` event, displaying a message once it's triggered.

### session.on("preStop")

Triggers when the session is just about to stop
		
**Example:**
```gml
session.on("preStop", function(){show_debug_message("Session about to stop");};
```
This assigns a callback function to the session `"preStop"` event, displaying a message once it's triggered.

### session.on("stopped")

Triggers when the session has stopped
		
**Example:**
```gml
session.on("stopped", function(){show_debug_message("Session stopped");};
```
This assigns a callback function to the session `"stopped"` event, displaying a message once it's triggered.

## Socket
### socket.session.on("ready")

Triggers when a player has toggled their `isReady` status

| Argument | Type | Description |
| --- | --- | --- |
| status | bool | Player's updated status |

**Example:**
```gml
var socket = sockets[isHost];
socket.session.on("ready", function(s){show_debug_message($"{displayName} has toggled their ready status to {s? "true: "false"}");};
```
This assigns a callback function to a socket session `"ready"` event, displaying a message once it's triggered.

### socket.session.on("finish")

Triggers when the player has finished their session, and is waiting for others. Their `isFinish` status is updated.

> **NOTE:** <br /> This event is initiated automatically once the session `"stopping"` event has been triggered.

**Example:**
```gml
var socket = sockets[isHost];
socket.session.on("finish", function(s){show_debug_message($"{displayName} finished their session");};
```
This assigns a callback function to a socket session `"finish"` event, displaying a message once it's triggered.

&nbsp;

# Options


# Methods

## Basics
### .session.ready([status])

Toggles session ready status. Will trigger [ready](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#ready) event.

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| status | bool | Set socket.session.ready status |

**Example:**
```gml
socket.session.ready(true);
```
This sets the local socket session ready status to ready.

&nbsp;

### .session.everyoneIsReady()

Returns whether all the connected sockets are ready.

**Returns:** bool

**Example:**
```gml
var sessionIsReady = socket.session.everyoneIsReady();
```
This checks to see if all players has readied up.

&nbsp;

### .session.start([timer], [callback])

If the local socket `isHost`, sends a start session request with timer to players, else if the local socket is a player, attempts to start their session. 
This function will trigger the [start]() events in described order.

> **NOTE:** <br /> In most cases if the session hasnt been started as yet, the server should initiate it, otherwise if the player is joining an active session it's fine for them to start it manually.

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| [timer] | real | Time in milliseconds to start the session |
| [callback] | Function | A one time callback to trigger during session `"started"` event |

**Example:**
```gml
socket.session.start(90, function(){show_debug_message("Session started");});
```
This starts the session in 90 seconds triggering a callback during session event `"started"` that will show "Session started".

&nbsp;

&nbsp;

### .session.stop([timer], [callback])

If local socket `isHost` sends a stop session request with timer to players, else if the socket is a player stops their session. It should be
noted in most cases if the session hasnt been stopped as yet, the server should initiate it, otherwise if the player lost connection or for whatever
reason you wish to leave the session pre-maturely it's fine for them to stop it manually. This function will trigger the following events in specific
order `"stopping", "preStop", "stopped"`.

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| [timer] | real | Time in milliseconds to stop the session |
| [callback] | Function | A one time callback to trigger during session `"stopped"` event |

**Example:**
```gml
socket.session.stop(90, function(){show_debug_message("Session stopped");});
```
This stops the session in 90 seconds triggering a callback during session event `"stopped"` that will show "Session stopped".

### .defineObjects(schemas)

Adds object(s) schema to session object introspector. To be managed. 

> **NOTE:** <br /> Each schema should have a `bgName` key depicting which object it belongs to. The key-value can be either be the `object_index` or the string name. You're also able to pass in a key-value `bgIsPlayer` bool depicting if the object is of a player.

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| objects | Array<Struct> | An array of structs with variables of the instance you wish to sync |

**Example:**
```gml
socket.session.defineObjects([
	{
		bgName: objPlayer, 
		bgIsPlayer: true, 
		hp: buffer_u8
	}
]);
```
This passes in a sechma of an object index objPlayer, also setting it as the player object.

Maps player's input to a buffer constant, and function that returns a state of the input

> **NOTE:** <br /> The buffer constant should encompass the input value.

### .session.defineInputs(callback)

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| sampler | Function | A function used to sample local user's input |

**Example:**
```gml
socket.session.defineInputs(function()
{
	right	= [buffer_bool, keyboard_check(vk_right)];
	left	= [buffer_bool, keyboard_check(vk_left)];
	up		= [buffer_bool, keyboard_check(vk_up)];
	down	= [buffer_bool, keyboard_check(vk_down)];
	shoot	= [buffer_bool, mouse_check_button(mb_left)];
	mouseX	= [buffer_f32, mouse_x];
	mouseY	= [buffer_f32, mouse_y];
});
```
This passes in a function that samples player's input.

Sets the internal player object index to the passed object asset.

### .session.setPlayerObject(callback)

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| obj | Object Asset | Object asset to set as managed player object |

**Example:**
```gml
socket.session.setPlayerObject(objPlayer);
```
This passes in a object asset named objPlayer to set as player's object.

Assigns the provided socket `.player` key the instance id

> **NOTE:** <br /> This method is scopped to the socket directly rather than socket.session.

### .bindPlayer(socket, id)

**Returns:** Socket

| Argument | Type | Description |
| --- | --- | --- |
| socket | Socket | Socket to bind instance too |
| id | Object Instance | Player instance id to bind to socket | 

**Example:**
```gml
socket.bindPlayer(sockets[socket.isHost], instance_create_depth(0, 0, 0, objPlayer));
```
This passes in a socket at index 0, or 1 depending on if the local socket `isHost` or not then binds a newly created objPlayer instance to it.

Unset the socket's `.player` key

> **NOTE:** <br /> This method is scopped to the socket directly rather than socket.session.

### .unbindPlayer(socket)

**Returns:** Id.Instance Player's `.player` instance

| Argument | Type | Description |
| --- | --- | --- |
| socket | Socket | Socket to unbind instance |

**Example:**
```gml
instance_destroy(socket.unbindPlayer(sockets[socket.isHost]));
```
This passes in a socket at index 0, or 1 depending on if the local socket `isHost` or not to unbind their objPlayer instance destroying it aswell.

Iterates over provided objects instances executing the callback. Can optional provide an argument to pass through.

> **NOTE:** <br /> This method is scopped to the socket directly rather than socket.session, and the callback function will be executed within the objects scope

### .forEachInstance(obj, callback, [arg])

**Returns:** real Amount of instances that were ran

| Argument | Type | Description |
| --- | --- | --- |
| obj | Object Asset or all | Object index to iterate over, can also pass in `all` |
| callback | Function | Function to execute |
| arg | any | Value to pass through function

**Example:**
```gml
socket.forEachInstance(objPlayer, function(uuid)
{
	if(bgId == uuid)
	{
		//Is local instance
	}
}, socket.uuid);
```
This passes in a objPlayer object, and a callback function that checks whether the instance id equals to the `socket.uuid`.
&nbsp;