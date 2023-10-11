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
* [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#events)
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
# Events
All events are triggered scoped to [Server](https://github.com/BahamaGames/BGMFTempWiki/wiki/Server) created by method [.createServer()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#createserver), and [Socket](https://github.com/BahamaGames/BGMFTempWiki/wiki/Socket) created by method [.createConnection()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net#createconnection)
***
&nbsp;
# Variables
| Key | Type | Description |
| --- | --- | --- |
| modulesCount | real | The amount of modules passed in. |
| modules | array | Modules passed in. |
***
&nbsp;