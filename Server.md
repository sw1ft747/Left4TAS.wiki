## Functionality
When round will start, will be automatically executed VScript file **left4tas.nut** depending on enabled cvar *tas_autorun_vscripts*

If *timer_auto* is enabled, plugin will start timer when round was (re)started, map was loaded or intro was finished, timer will be stopped if transition to the next level was started or survivors were escaped during finale

## Console Variables
ConVar | Default value | Type | Description
--- | --- | --- | ---
category_no_director | 0 | bool | No Director category
category_no_survivor_bots | 0 | bool | No Survivor Bots category
tas_timescale | 1.0 | float | Set server's timescale
tas_autoexec_configs | 1 | bool | Autoexec the following files: tas_round_start.cfg, tas_map_load.cfg, tas_intro_finish.cfg, tas_round_end.cfg
tas_autorun_vscripts | 1 | bool | Autorun left4tas.nut file before round will start
tas_timer_callbacks | 1 | bool | Call VScripts callbacks OnTimerStart and OnTimerEnd
timer_auto | 0 | bool | Auto start/end the timer

## Console Commands

ConVar | Usage | Description
--- | --- | ---
tas_tp | tas_tp [x] [y] [z] [optional: pitch] [optional: yaw] | Teleport to beginning position, optional: snap eye angles
tas_setcvar | tas_setcvar [cvar_name] [value] | Set a value of the given ConVar
tas_setname | tas_setname [index] [name] | Set client's name
tas_fake | tas_fake [optional: name] [optional: team] | Create a fake client
tas_idle | tas_idle [mode: 0 - index, 1 - character] [index/character]; Characters: 0 - Nick/Bill, 1 - Rochelle/Zoey, 2 - Coach/Louis, 3 - Ellis/Francis | Go to IDLE mode
tas_take | tas_idle [mode: 0 - index, 1 - character] [index/character] | Take over a bot
timer_set_segment_time | timer_set_segment_time [in-game time] [precise time] | Set the time from previous segment
timer_start |  | Start the timer
timer_stop |  | Stop the timer
timer_reset |  | Reset the timer
timer_print_time |  | Print the current/total time
timer_print_ticks |  | Print the current/total ticks
dump_netprops |  | Dump in the file 'netprops.txt' network properties of all classes
dump_netprops_class | dump_netprops_class [classname] | Dump in the file 'netprops.txt' network properties of a given class