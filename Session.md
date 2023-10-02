### About
Session module builds upon the [Net](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net) module allowing you to create sessions, and introduces the core functionality to grouping, instance sync methods.
&nbsp;

### Prerequisite Modules
* [Net](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net)
&nbsp;

### Sync Modules
* [Lockstep](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep)
* [StateInterpolation](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation)

### Documentation
* [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#events)
	1. [Core](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#core)
		* ["starting"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#starting)
		* ["preStart"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#prestart)
		* ["started"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#started)
		* ["stopping"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#stopping)
		* ["preStop"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#preStop)
		* ["stopped"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#stopped)
        * ["encodeInputStruct"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#encodeinputstruct)
	
	2. [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#socket)
		* ["ready"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#ready)
		* ["finish"](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#finish)
* [Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#variables)
* [Options](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#options)
* [Methods](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#methods)
	* [.setOptions(opts)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionsetoptionsopts)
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
&nbsp;

# Events
## Core
These events are triggered within the local socket scope `session`
### "starting"

Triggers when the session has been requested to start
		
| Argument | Type | Description |
| --- | --- | --- |
| timer | real | Time it takes in seconds before the session starts |
		
**Example:**
```gml
session.on("starting", function(t){show_debug_message($"Session starting in {t} secs");};
```
This assigns a callback function to the session `"starting"` event, displaying a message once it's triggered.
***

### "preStart"

Triggers when the session is just about to start
		
**Example:**
```gml
session.on("preStart", function(t){show_debug_message("Session about to start");};
```
This assigns a callback function to the session `"preStart"` event, displaying a message once it's triggered.
***
### "started"

Triggers when the session has started
		
**Example:**
```gml
session.on("started", function(t){show_debug_message("Session started");};
```
This assigns a callback function to the session `"started"` event, displaying a message once it's triggered.
***
### "stopping"

Triggers when the session has been requested to stop
		
| Argument | Type | Description |
| --- | --- | --- |
| timer | real | Time it takes in seconds before the session stops |
		
**Example:**
```gml
session.on("stopping", function(t){show_debug_message($"Session stopping in {t} secs");};
```
This assigns a callback function to the session `"stopping"` event, displaying a message once it's triggered.
***
### "preStop"

Triggers when the session is just about to stop
		
**Example:**
```gml
session.on("preStop", function(){show_debug_message("Session about to stop");};
```
This assigns a callback function to the session `"preStop"` event, displaying a message once it's triggered.
***
### "stopped"

Triggers when the session has stopped
		
**Example:**
```gml
session.on("stopped", function(){show_debug_message("Session stopped");};
```
This assigns a callback function to the session `"stopped"` event, displaying a message once it's triggered.
***
### "encodeInputStruct"

Triggers before inputs are sent, encoding the updated inputs that were provided using [.defineInputs(callback)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessiondefineinputscallback). You can remove this event and manually set the values accordingly to save on some cpu.
***
**Example:**
```gml
session
.removeAllListeners("encodeInputStruct")
.defineInputs(function(i)
{
	var k	= keyboard_check(vk_right);
	i.right = k;
	right	= [buffer_bool, k];
	
	k	= keyboard_check(vk_left);
	i.left	= k;
	left	= [buffer_bool, k];
})
```
This removes removes the middleware `"encodeInputStruct"` from encoding the input struct that will be sent, and manually updates the input struct within the definition callback.
***
## Socket
These events are triggered within the specify socket `session` scope.
### "ready"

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
***
### "finish"

Triggers when the player has finished their session, and is waiting for others. Their `isFinish` status is updated.

> **NOTE:** <br /> This event is initiated automatically once the session `"stopping"` event has been triggered.

**Example:**
```gml
var socket = sockets[isHost];
socket.session.on("finish", function(s){show_debug_message($"{displayName} finished their session");};
```
This assigns a callback function to a socket session `"finish"` event, displaying a message once it's triggered.
***
&nbsp;
# Variables
`RemoteAccess` represents whether the key is accessible by all sockets or just the local.
| Key | Type | Description | RemoteAccess|
| --- | --- | --- | --- |
| state | string | The current state the session is in. `"starting", "started", "stopping", "stopped"` | false |
| realFrame | real | The total amount of frames ran | false |
| localFrame | real | The total amount of frames processed locally | false |
| remoteFrame | real | The last recieved frame from remote connections | false |
| localFrameAdvantage | real | The advantage difference between localFrame and remoteFrame | false |
| remoteFrameAdvantage | real | The advantage difference between remoteFrame and localFrame | false |
| rift | float | The average difference between `localFrameAdvantage`, and `remoteFrameAdvantage` | false |
| maxPredictions | real | The maximum amount of predictions the player can make | false |
| instanceIds | struct | A struct containing all managed instance `bgId` | false |
| startTime | real | The time the session was schedule to start | false |
| time | real | The estimated sync current time of the session | false |
| startCounter | real | | false |
| room | Object Assest | Current room you're in | false |
| roomName | string | Current room name that you're in | false |
| debugStats | struct | A struct with details about the session | false |
| finalized | bool | Depicts whether or not the session was finalized | false |
| prototype | Server or Socket | Interface to the caller class `Socket` or `Server`| false |
| net | Net | Interface to the `prototype.net` | false |
| isHost | bool | Depicts whether or not the socket is the host | true |
| isReady | bool | Depicts whether or not the socket is ready | true |
| isFinish | bool | Depicts whether or not the socket has finished their session | true |
| player | Object Instance | Sockets player instance `socket.player` | true |
***
&nbsp;
# Options

| Key | Type | Description | Default Value
| --- | --- | --- | --- |
| userStepEvent | real | User event index that all instances simulate their step event. | 0 |
| riftSlowInterval | real | How many frames must pass before the game can drop a frame. | 7 |
| riftSlowThreshold | real | How many frames ahead can the game progress before it slows down. | 2.5 |
| frameSkipEnabled | bool | Whether or not to process an additional frame if the game is running below 60fps. | true |
| maxInputsPerPacket | real | How many inputs can be bundled up to send to the server. | `all` |
| maxPredictions | real | How far ahead can the local player progress without remote state. | 300 |
| maxInstanceReactivationPerTick | real | In the case of creating an instance before the session was finalized, and instance's where cached. How many instance's to reactive per tick. | `all` |
| processServerInput | bool | Whether or not the server should process their own inputs. | false |

***
&nbsp;
# Methods
### .session.setOptions(opts)

Sets session options.

> **NOTE:** <br /> Options should be set before finalization, and `"starting"` event. The keys should be used for **READ ONLY** purposes.

**Returns:** Session

| Argument | Type | Description |
| --- | --- | --- |
| opts| struct | Options to update |

**Example:**
```gml
socket.session.setOptions({
    userStepEvent: 1
});
```
This changed the `userStepEvent` from it's default value 0 to 1.
***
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
***
### .session.everyoneIsReady()

Returns whether all the connected sockets are ready.

**Returns:** bool

**Example:**
```gml
var sessionIsReady = socket.session.everyoneIsReady();
```
This checks to see if all players has readied up.
***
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
***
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
***
### .session.defineObjects(schemas)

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
***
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
***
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
***
Assigns the provided socket `.player` key the instance id

> **NOTE:** <br /> This method is scoped to the socket directly rather than socket.session.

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
***
Unset the socket's `.player` key

> **NOTE:** <br /> This method is scoped to the socket directly rather than socket.session.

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
***
Iterates over provided objects instances executing the callback. Can optional provide an argument to pass through.

> **NOTE:** <br /> This method is scoped to the socket directly rather than socket.session, and the callback function will be executed within the objects scope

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
***