### About
Net module builds upon GameMaker native network_* functions removing the need to work with pesky buffers, and packet management.
&nbsp;

### Prerequisite Modules
* [Server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server)
* [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket)
* [Logger](https://github.com/BahamaGames/BGMFTempWiki/wiki/Logger)
* [ProtoBuilder](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder)
&nbsp;

### Documentation
* [Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#variables)
* [Methods](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#methods)
	* [.createServer()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#createserver)
	* [.createConnection()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#createconnection)
	* [.destroy()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#destroy)
	* [.cleanup()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#cleanup)
	* [.stepEventAddSocket(socket)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#stepeventaddsocketsocket)
	* [.stepEventRemoveSocket(socket)](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#stepeventremovesocketsocket)
	* [.stepEventRemoveAllSockets()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#stepeventremoveallsockets)
	* [.logger](https://github.com/BahamaGames/BGMFTempWiki/wiki/Logger)
	* [.log](https://github.com/BahamaGames/BGMFTempWiki/wiki/Logger)
	* [.protobuilder](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder)
	* [.createError](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder#createerror)
	* [.createResult](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder#createresult)
	* [.createRequest](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder#createrequest)
	* [.createNotification](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder#createnotification)
	* [.decodeBuffer](https://github.com/BahamaGames/BGMFTempWiki/wiki/ProtoBuilder#decodebuffer)
&nbsp;
# Variables
| Key | Type | Description |
| --- | --- | --- |
| modulesCount | real | The amount of modules passed in. |
| modules | array | Modules passed in. |
***
&nbsp;
# Methods
### .createServer()

Creates a [Server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server)

**Returns:** [Server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server)

**Eaxmple:**
```gml
var server = net.createServer();
```
This creates a [server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server) ready to listen for [socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket) connections.
***
### .createConnection()

Creates a [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket)

**Returns:** [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket)

**Eaxmple:**
```gml
var socket = net.createConnection();
```
This creates a [socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket) ready to connect to a [server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server) that's listening.
***
### .destroy()

Destroys the net instance stooping all [servers](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server), and [sockets](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket) cleaning up data.

**Returns:** N/A

**Example:**
```gml
net.destroy();
```
This destroys a previously created net instance.
***
### .cleanup()

Executes all net instance's [.destroy()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#destroy) method.

**Returns:** N/A

**Example:**
```gml
net.cleanup();
```
This cleans up all traces of net instances including the caller.
***
### .step()

Executes all sockets `.step` event that were passed in from [.stepEventAddSocket(socket)]().

**Returns:** self

**Example:**
```gml
//within a object's step event
net.step();
```
This executes all sockets `.step` event that were passed in from [.stepEventAddSocket(socket)]() within a object's step event.
###
