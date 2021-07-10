## Console Variables
ConVar | Default value | Type | Description
--- | --- | --- | ---
wait_frames_pause | 0 | bool | Pause execution of wait_frames commands
tas_autojump | 1 | bool | Player automatically re-jumps while holding jump button
tas_setpitch | 0 | float | Set the Pitch angle
tas_setyaw | 0 | float | Set the Yaw angle
tas_setanglespeed | 360 | float | Speed of setting angles when using tas_setpitch/tas_setyaw
tas_strafe | 0 | bool | Enabled TAS strafing
tas_strafe_autojump | 0 | bool | If enabled, jumps automatically when it's faster to move in the air than on ground
tas_strafe_autojump_min | 200 | float | Min. velocity on ground to jump
tas_strafe_autojump_max | 260 | float | Max. velocity on ground to jump
tas_strafe_yaw | "" | float | Yaw to strafe
tas_strafe_buttons | "" | integer | Sets the strafing buttons. The format is 4 digits together: <AirLeft><AirRight><GroundLeft><GroundRight>. The default (auto-detect) is empty string: Table of buttons: 0 - W, 1 - WA, 2 - A, 3 - SA, 4 - S, 5 - SD, 6 - D, 7 - WD
tas_strafe_vectorial | 0 | bool | Determines if strafing uses vectorial strafing
tas_strafe_vectorial_increment | 2.5 | float | Determines how fast the player yaw angle moves towards the target yaw angle. 0 for no movement, 180 for instant snapping. Has no effect on strafing speed
tas_strafe_vectorial_offset | 0 | float | Determines the target view angle offset from tas_strafe_yaw
tas_strafe_vectorial_snap | 170 | float | Determines when the yaw angle snaps to the target yaw. Mainly used to prevent ABHing from resetting the yaw angle to the back on every jump
tas_strafe_ignore_ground | 0 | bool | Strafe only when in air
tas_strafe_tickrate | "" | integer | Sets the value of tickrate used in strafing. If empty, uses the default value: 30
tas_force_wishspeed_cap | "" | float | Sets the value of the wishspeed cap used in TAS calculations. If empty, uses the default value: 30

## Console Commands

ConVar | Usage | Description
--- | --- | ---
wait_frames | wait_frames [count] [command] | Execute a given command after a certain number of game frames
tas_create_trigger | tas_create_trigger [exec. file] [start: x] [start: y] [start: z] [end: x] [end: y] [end: z] | Create a trigger for listening client's position in the given box coordinates
tas_setangles | tas_setangles [pitch] [yaw] [frames] | Set pitch and yaw angles
dump_recvprops_class | dump_recvprops_class [classname] | Dump in the file 'recvprops.txt' receive properties of a given class
wait_frames_clear_queue |  |  Clear the queue of wait_frames
tas_remove_triggers |  | Remove all triggers
dump_recvprops |  | Dump in the file 'recvprops.txt' receive properties of all classes