## Configuration files
> tas_round_start.cfg

Executed when round was (re)started

> tas_map_load.cfg

Executed when map was loaded from command: ***map <mapname>***

> tas_intro_finished.cfg

Executed when intro was finished

> tas_round_end.cfg

Executed when segment was finished from level transition or survivors were escaped

> tas_plugin_load.cfg

Executed when the plugin was loaded

## VScripts
Server module calls two VScript functions when segment was started/ended: *OnTimerStart* and *OnTimerStop*

> OnTimerStart

This function takes 1 argument: segment type (0 - round (re)started, 1 - map loaded, 2 - intro finished, 3 - custom, via *timer_start*)

Signature:
```cpp
void OnTimerStart(int type)
```

> OnTimerStop

Signature:
```cpp
void OnTimerStop(void)
```