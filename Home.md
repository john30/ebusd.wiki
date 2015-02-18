Welcome to the ebusd wiki!

ebusd is a daemon for handling communication with [eBUS](http://en.wikipedia.org/wiki/EBUS_%28serial_buses%29) devices connected to a 2-wire bus system. It is known to run fine on regular PC hardware as well as on smaller devices like Fritzbox and Raspberry Pi.

The eBUS protocol defines 25 master devices plus 203 pure slave devices and a broadcast address. Each master also has a dedicated slave address.

The [configuration](4.-Configuration) of ebusd depends a lot on the sent/received messages and their structure. A lot of the bus communication was already identified for some Vaillant heat pumps and associated devices. These configuration files are maintained here: [ebusd-configuration](https://github.com/john30/ebusd-configuration).
More information on how to write your own configuration files can be found here: [Configuration](4.-Configuration)

For installing and building ebusd from the sources, see here: [Build and install](1.-Build-and-install)

Major releases for Debian i386, amd64, and armhf (Raspberry Pi) will be supplied with installable package files. See the [latest release info](../releases/latest) for downloading such a package.

How to run ebusd is explained here: [Run](2.-Run)

In order to read data from or send commands to eBUS devices with a running ebusd, you can either use a TCP simple client like "telnet" or "nc" (netcat) or use the ebusd provided client "ebusctl". More information about the ebusd tools can be found here: [Tools](5.-Tools)

The documentation of the available commands when talking to ebusd is available here: [Commands](3.-Commands)