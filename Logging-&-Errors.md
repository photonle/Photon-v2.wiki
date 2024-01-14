Photon 2 uses a work-in-progress internal logging system for information and debugging. It is designed for use by both content developers and users reporting potential bugs.

# Log Files
Photon 2 outputs to two different log files. For server logging:
```
garrysmod/data/photon_v2/sv_log.txt
``` 
And for client logging:
```
garrysmod/data/photon_v2/cl_log.txt
``` 

Since Photon 2's components are client-side only, most of the logging activity occurs in `cl_log.txt`.

```
Start of CLIENT log file [Photon 2.0.18 (BETA)]

02:38:39        (Library)  Registering [Components] library entry [photon_fedsig_micropulse_ultra<isp20chgr:3>]
02:38:40 [WARN] (Vehicle)  Vehicle target [nonexistent_vehicle] does not appear to exist. Ensure the name is correct and you have the required addons.
```

Each message is logged with a `HH:MM:SS` local timestamp, `[message type]` (e.g. warning) and `(origin tag)`. Informational messages show a blank space instead of an actual message type so messages with problems are easy to identify at a glance in the log file.

Log files are also reset at the start of every server session (or single-player game load).

# In-Game Options
![image](https://github.com/photonle/Photon-v2/assets/5350086/b4ffda68-12a0-485a-bd33-6c821488c27f)

Options relating to this feature can be accessed from the Photon 2 context menu in any Sandbox-derived gamemode by pressing and holding `C`, and clicking the "Photon 2" menu at the top, and then moving your cursor to the "Logging & Errors" sub menu.

## Display Log in Console
![image](https://github.com/photonle/Photon-v2/assets/5350086/48828d0b-8051-4c67-9020-3137f3b8e766)

This option enables all Photon 2 log messages to also appear in the game console so viewing the dedicated log file for information is not strictly necessary. Due to the volume of messages that may appear, this is only recommended when actively troubleshooting or working on something related to Photon 2.

## Display Errors in Chat
![image](https://github.com/photonle/Photon-v2/assets/5350086/84a84777-2623-480b-b8f5-fd43b8eacab0)

This option causes _caught_ errors in the Photon 2 logging system to also appear in chat. These messages only appear to the local users who enable them, and are generally errors intentionally thrown by Photon 2 for specific and relevant reasons. (Note that this feature cannot intercept and display all errors related to Photon 2.)