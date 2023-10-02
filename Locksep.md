### About
Lockstep module builds upon the [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session) module allowing you to synchronize instances with ease.
All [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#events), [Options and Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#options-and-variables), are scoped to the session.
&nbsp;

### Prerequisite Modules
* [Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session)
&nbsp;

### Documentation
* [Initiate](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#initiate)
* [Events](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#events)
	* ["step"](https://github.com/BahamaGames/BGMFTempWiki/wiki/StateInterpolation#step)
* [Options and Variables](https://github.com/BahamaGames/BGMFTempWiki/wiki/Lockstep#options-and-variables)
&nbsp;

# Initiate
[Session](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session) module must be present before passing into [Net](https://github.com/BahamaGames/BGMFTempWiki/wiki/Net).
```gml
net = new Net(Session, Lockstep)
```
***
# Events
### "step"

Triggers every frame updating game state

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
This assigns a callback function to the session `"step"` event. Since an event was provided it override the default so we must manually process
the game state. We did so by executing [session_step_event]().
***
# Options and Variables
The following options can be set using [session.setOptions()](https://github.com/BahamaGames/BGMFTempWiki/wiki/Session#sessionsetoptionsopts), the variables can also be used for ***READ ONLY*** purposes.
| Key-Variable | Type | Description | Default Value |
| --- | --- | --- | --- |
| inputDelay | real | The delay to apply to all inputs. | 15 |