# About
BGMF is an event driven micro service framework where both client, and game server are written in GameMaker. In addition there are backend services such as account, matchmaker, and server scaler written in js, and built as docker images to be deployed within a container orchestration environment such as k8s.
The core framework functionality is centered around ```events``` similar to js EventEmitter. Some modules are also prerequisites to utilize, further info on them would be found in respective repos. This is a general overview of collective modules.

# Features
* [Logger](https://github.com/BahamaGames/Logger)
* [ProtoBuilder]()
* Instance pooling
* Fluent interface

# Documentation
* [Quick start](https://github.com/BahamaGames/BGMFTempWiki/wiki/Quick-start)

# Modules
* [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session)
* [StateInterpolation](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation)