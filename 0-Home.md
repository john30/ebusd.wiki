Welcome to the ebusd wiki!

ebusd is a daemon for handling communication with [eBUS](http://en.wikipedia.org/wiki/EBUS_%28serial_buses%29) devices connected to a 2-wire bus system. It is known to run fine on a regular PC hardware as well as on smaller devices like Fritzbox and Raspberry Pi.

The eBUS protocol defines 25 master devices plus 203 pure slave devices as well as a broadcast address. Each master also has a dedicated slave address.

The [configuration](https://github.com/john30/ebusd/wiki/Configuration) of ebusd depends a lot on the sent/received messages and their structure. A lot of the bus communication was already identified for some Vaillant heat pumps and associated devices. These configuration files are maintained here: [ebusd-configuration](https://github.com/john30/ebusd-configuration).
More information on how to write your own configuration files can be found here: [Configuration](https://github.com/john30/ebusd/wiki/Configuration)

For installing, building and running ebusd, see here: [Getting started](https://github.com/john30/ebusd/wiki/Getting-started)

In order to read data from or send commands to eBUS devices with a running ebusd, you can either use a TCP simple client like "telnet" or "nc" (netcat) or use the ebusd provided client "ebusctl". More information about the ebusd tools can be found here: [Tools](https://github.com/john30/ebusd/wiki/Tools)

The documentation of the available commands when talking to ebusd is available here: [Commands](https://github.com/john30/ebusd/wiki/Commands)