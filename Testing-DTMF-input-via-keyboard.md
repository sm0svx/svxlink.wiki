Svxlink has the function to pass suitable ( 0-9, A-D, *, #, Q ) keyboard input as simulated DTMF codes.

This for example can help with testing if you dont have radios hooked up or working.

These can be entered at the terminal after starting up the svxlink binary (not in daemon mode)

An example of a successful received key press "1" input:` SimplexLogic_Port1: digit=1`

Currently this will input the DTMF into the first Logic listed in the LOGICS section in settings svxlink.conf

Also currently this only work if the --logfile parameter is not used in startup.