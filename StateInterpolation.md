### About
StateInterpolation module builds upon the session module allowing you to synchronize instances within a grid.
All [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#events), [Options and Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#options-and-variables), [Method]() are scopped to the session.
&nbsp;

### Prerequisite Modules
* [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session)
&nbsp;

### Documentation
* [Initiate](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#initiate)
* [Enums](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#enums)
* [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#events)
	* ["step"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononstep)
	* ["playerReconcile"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononplayerreconcile)
	* ["instanceCreate"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononinstancecreate)
	* ["instanceUpdate"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononinstanceupdate)
	* ["instanceDestroy"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononinstancedestroy)
	* ["processInputs"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononprocessinputs)
	* ["validateInput"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessiononvalidateinput)
* [Options and Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#options-and-variables)
* [Functions]()
* [Methods](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#methods)
	* [.instanceInit(opts)](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessionsetoptionsopts)
	* [.instanceLerp([status])](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessionreadystatus)
	* [.instanceUpdate()](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessioneveryoneisready)
	* [.drawGrid([timer], [callback])](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#sessionstarttimer-callback)
&nbsp;

# Initiate
[Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session) module must be present before passing into [Net](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net).
```gml
net = new Net(Session, StateInterpolation)
```
***
# Enums
| SI_CHUNK |
| --- |
| Access a chunk within the grid data |

| Constant | Description | Example |
| --- | --- | --- |
| X | The chunk's x index within the grid array | grid[inst.bgChunkId[SI_CHUNK.X]] |
| Y | The chunk's y index within the grid array | grid[inst.bgChunkId[SI_CHUNK.X], inst.bgChunkId[SI_CHUNK.Y]] |
| INSTANCES | The chunk's instance list within the grid array | grid[inst.bgChunkId[SI_CHUNK.X], inst.bgChunkId[SI_CHUNK.Y]][SI_CHUNK.INSTANCES] |
| PLAYERS | The chunk's player list within the grid array | grid[inst.bgChunkId[SI_CHUNK.X], inst.bgChunkId[SI_CHUNK.Y]][SI_CHUNK.PLAYERS] |

| SI_INSTANCE_INIT_FLAGS |
| --- |
| Assigns flags to instances to control how they should be managed |

| Constant | Description |
| --- | --- |
| MASK | Mask for all related bitflags |
| RELOAD_ROOM_INSTANCE | Set whether to reload instance's that were placed within the room via the room editor |
| SYNC | Set whether to sync the instance state |
| ONE_TIME_SYNC | Set whether to only sync the instance once per player |
| IS_PLAYER | A composite flag of SYNC + RECONCILIATE + INTERPOLATE |
| IS_PROJECTILE | A composite flag of ONE_TIME_SYNC |
| INTERPOLATE | Set whether the instance should interpolate between states `(ONLY EFFECTS PLAYER INSTANCES)` |
| RECONCILIATE | Set whether the instance should reconcile with the server `(ONLY EFFECTS PLAYER INSTANCES)` |
| EXTRAPOLATE | Set whether the instance should extrapolate their state |
***
# Events
### session.on("step")

Trggers every frame updating game state

> **NOTE:** <br /> If provided before session was finalized. We must manually run instance's user event we wish to sync.

| Argument | Type | Description |
| --- | --- | --- |
| [frame] | real | The `realFrame` the step was executed on |
		
**Example:**
```gml
session.on("step", function(f)
{
	show_debug_message($"Running frame {f}");
	session_step_event(); 
};
```
This assigns a callback function to the session `"step"` event. Since an event was provided it overrided the default so we must manually process
the game state. We did so by executing [session_step_event]().
***
### session.on("playerReconcile")

Triggers when the local player receives the authorative state from the server

> **NOTE:** <br /> If provided before session was finalized. We must manually reconcile the player's state.

| Argument | Type | Description | Default callback |
| --- | --- | --- | --- |
| id | Object Instance | The player instance id |
| state | struct | The state to apply to the player instance |
		
**Example:**
```gml
session.on("playerReconcile", function(inst, state)
{
	show_debug_message($"Reconciling with the server");
	instance_state_apply(inst, state);
};
```
This assigns a callback function to the session `"playerReconcile"` event. Since an event was provided it overrided the default so we must manually 
reconcile the player's state. We did so by executing [instance_state_apply]().
***
### session.on("instanceCreate")

Triggers when a new instance was detected during `"loadState"` event

> **NOTE:** <br /> If provided before session was finalized. We must manually create the instance passing back their id.

| Argument | Type | Description |
| --- | --- | --- |
| state | struct | The state to create the instance with |
		
**Example:**
```gml
session.on("instanceCreate", function(state)
{
	show_debug_message($"Creating a {state.bgObjectName} with bgId {state.bgId}");
	return bg_instance_create_depth(state.x, state.y, state.depth, asset_get_index(state.bgObjectName), state);
};
```
This assigns a callback function to the session `"instanceCreate"` event. Since an event was provided it overrided the default so we must manually 
create the instance at the desired state. We did so by executing [bg_instance_create_depth]().
***
### session.on("instanceUpdate")

Triggers when the local player receives the authorative state from the server

> **NOTE:** <br /> If provided before session was finalized. We must manually update the instance's state.

| Argument | Type | Description |
| --- | --- | --- |
| id | Object Instance | The instance id |
| state | struct | The state to apply to the instance |
		
**Example:**
```gml
session.on("instanceUpdate", function(inst, state)
{
	show_debug_message($"Updating instance ${inst.bgId} state");
	instance_state_apply(inst, state);
};
```
This assigns a callback function to the session `"instanceUpdate"` event. Since an event was provided it overrided the default so we must manually 
update the instance's state. We did so by executing [instance_state_apply]().
***
### session.on("instanceDestroy")

Triggers when the local player receives the authorative state from the server, and detects an instance shouldnt exists.

> **NOTE:** <br /> If provided before session was finalized. We must manually "destroy" the instance.

| Argument | Type | Description |
| --- | --- | --- |
| id | Object Instance | The instance id |
		
**Example:**
```gml
session.on("instanceDestroy", function(inst, state)
{
	show_debug_message($"Caching instance ${inst.bgId}");
	bg_instance_destroy(inst);
};
```
This assigns a callback function to the session `"instanceDestroy"` event. Since an event was provided it overrided the default so we must manually 
"destroy" the instance(remove it from session instances). We did so by executing [bg_instance_destroy]().
***
### session.on("processInputs")

Triggers when the local player is about to send their inputs.

> **NOTE:** <br /> If provided before session was finalized. We must manually check inputs, and that the function MUST return a bool value

| Argument | Type | Description |
| --- | --- | --- |
| inputs | struct | A struct with the current state of player's inputs |
		
**Example:**
```gml
session.on("processInputs", function(input)
{
	show_debug_message($"Checking if any inputs were pressed");
	return session_inputs_pressed(inst);
};
```
This assigns a callback function to the session `"processInputs"` event. Since an event was provided it overrided the default so we must manually 
check the input state returning a bool on if we should send the input or not. We did so by executing [session_inputs_pressed]() returning it's value.
***
### session.on("validateInput")

Triggers when the server received inputs from a player

> **NOTE:** <br /> If provided before session was finalized. We must manually check inputs, and that the function MUST return a bool value

| Argument | Type | Description |
| --- | --- | --- |
| inputs | struct | A struct with the player's inputs |
		
**Example:**
```gml
session.on("validateInput", function(input){return true;};
```
This assigns a callback function to the session `"validateInput"` event. Since an event was provided it overrided the default so we must manually 
check the input state returning a bool on if we should process their input or not. In this case we accept their input's as is.
***
# Options and Variables
The following options can be set using [session.setOptions()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionsetoptionsopts), the variables can also be used for ***READ ONLY*** purposes.
| Key-Variable | Type | Description | Default Value |
| --- | --- | --- | --- |
| connectionIsDirect | bool | Whether the connection between server, and client is direct | true |
| gridX | real | The x position of the grid within the room. CANNOT be less than 0 or greater than `room_width` | 0 |
| gridY | real | The y position of the grid within the room. CANNOT be less than 0 or greater than `room_height` | 0 |
| gridWidth | real | The width of the grid. CANNOT be less than or equal to 0 or greater than  | `room_width` |
| gridHeight | real | The height of the grid. CANNOT be less than or equal to 0 or greater than  | `room_height` |
| chunkWidth | real | The width of each chunk. CANNOT be less than or equal to 0 or greater than  | `room_width` |
| chunkHeight | real | The height of each chunk. CANNOT be less than or equal to 0 or greater than  | `room_height` |
| maxProcessInputs | real | How many inputs can the server process within a single step | `all` |
| maxReconciliation | real | How many frames can the local player reconcilate within a signe step, if exceeds will simply snap to state | `all` |
| serverFps | real | How fast should the server update it's state | `game_get_speed(gamespeed_fps)` |
| serverTickrate | real | How often should the server send state updates to players | `game_get_speed(gamespeed_fps)` |
| clientFps | real | How fast should the client update it's state | `game_get_speed(gamespeed_fps)` |
| clientTickrate | real | How often should the client send their inputs to the server | `game_get_speed(gamespeed_fps)` |