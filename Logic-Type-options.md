The first of variable set in the "LOGIC" section of svxlinx.conf is "TYPE"

see: http://www.svxlink.org/doc/man/man5/svxlink.conf.5.html

There are the following types:  [todo: add brief summary of each]
* Simplex
* Repeater
* Reflector
* Dummy

So in combination with with your Logic.tcl event file it harnesses the functions in the respectively loaded (type)Logic.cpp source files in 

`/svxlink/src/svxlink/svxlink/`

These are overrides on the base Logic.cpp in the same location.
