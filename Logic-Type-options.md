The first of variable set in the "LOGIC" section of svxlinx.conf is "TYPE"

see: http://www.svxlink.org/doc/man/man5/svxlink.conf.5.html

There are the following types: 
* Simplex
* Repeater
* Reflector
* Dummy

Some insight into their unique behavior can be understood by looking at their (type)Logic.cpp source files in the 
/svxlink/src/svxlink/svxlink/ folder.

These are extensions on the base Logic.cpp in the same location.
