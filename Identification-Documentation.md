The three stock core identification methods: short, long and manual are specified in

  `  /usr/share/svxlink/events.d/Logic.tcl`

_(Unless overridden or expanded on by LOGICS loaded in svxlink.conf and their event scripts of the same filename in /usr/share/svxlink/events.d)_

manual_identification {} is triggered by the reserved DTMF command `* #`

send_short_ident{} & send_long_ident{} are also specified here as triggered by settings in your [svxlink.conf](http://www.svxlink.org/doc/man/man5/svxlink.conf.5.html)