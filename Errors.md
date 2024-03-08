# Logging & Errors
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

# About Errors
Seeing a Photon 2 error but you're not sure what it means? Check this list for more information. Can't find it, or don't understand? Create a new thread in `#v2-support` on the Photon Community Discord.

## Failed to register...
This means an error occurred while Photon 2 was initializing a library entry. 

If you're a general user, you are most likely missing one or more required addons for content you just downloaded. You should:

1. Check that you are subscribed to every required addon.

![image](https://github.com/photonle/Photon-v2/assets/5350086/6970d72f-df83-46f4-8e89-c33e3a55382d)

2. Verify don't have a required addon disabled.

![image](https://github.com/photonle/Photon-v2/assets/5350086/0cb90fe4-7b7c-4d63-a51d-0142c450cc49)

3. Report the error the addon author.

If you continue to see errors, you should report the problem to the author of the addon. There is possibly a conflict in their code or their addon is incompatible with the latest version of Photon 2.

If you're a content developer and you see this error on your own entry, it means there's a problem with your code and your entry will not be loaded.

# Errors
