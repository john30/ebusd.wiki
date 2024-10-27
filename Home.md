# Welcome to the [ebusd](https://github.com/john30/ebusd) wiki! [![Donate](https://www.paypalobjects.com/en_GB/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=5Y52QSKVXLYQG) [![Spenden](https://www.paypalobjects.com/de_DE/DE/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=PVKDZ26NWX6GJ)

[ebusd](https://github.com/john30/ebusd) is a daemon for handling communication with [eBUS](http://en.wikipedia.org/wiki/EBUS_%28serial_buses%29) devices connected to a 2-wire bus system ("energy bus" used by numerous heating systems).

It is known to run fine on regular PC hardware as well as on smaller devices like Fritzbox and Raspberry Pi. In order to use it, a [hardware interface](6.-Hardware) is necessary.

## Features
The main features of the daemon are:

 * use one of these device connections:
   * serial (via USB or integrated UART)
   * TCP
   * UDP
   * enhanced ebusd protocol allowing arbitration to be done directly by the hardware, e.g. for recent
     * [eBUS Adapter Shields C6](https://adapter.ebusd.eu/v5-c6/) and [v5](https://adapter.ebusd.eu/v5/),
     * [adapter v3.1](https://adapter.ebusd.eu/v31)/[v3.0](https://adapter.ebusd.eu/v3), or
     * [ebusd-esp firmware](https://github.com/john30/ebusd-esp/)
 * auto-discover device connection via mDNS
 * actively send messages to and receive answers from the eBUS
 * passively listen to messages sent on the eBUS
 * answer to messages received from the eBUS
 * regularly poll for messages
 * cache all messages
 * scan for bus participants and automatically pick matching message definition files from config web service at ebusd.eu (or alternatively local files)
 * parse messages to human readable values and vice versa via message definition files
 * automatically check for updates of daemon and message definition files
 * pick preferred language for translatable message definition parts
 * grab all messages on the eBUS and provide decoding hints
 * send arbitrary messages from hex input or inject those
 * log messages and problems to a log file
 * capture messages or sent/received bytes to a log file as text
 * dump received bytes to binary files for later playback/analysis
 * listen for [command line client](3.1.-TCP-client-commands) connections on a dedicated TCP port
 * provide a rudimentary HTML interface
 * format messages and data in [JSON on dedicated HTTP port](3.2.-HTTP-client)
 * publish received data to [MQTT topics](3.3.-MQTT-client) and vice versa (if authorized)
 * announce [message definitions and status by MQTT](MQTT-integration) to e.g. integrate with [Home Assistant](https://www.home-assistant.io/) using [MQTT Discovery](https://www.home-assistant.io/integrations/mqtt#mqtt-discovery)
 * support MQTT publish to [Azure IoT hub](https://docs.microsoft.com/en-us/azure/iot-hub/) (see [MQTT integration](MQTT-integration))
 * act as a [KNX device](3.4.-KNX-device) by publishing received data to KNX groups and answer to read/write requests from KNX, i.e. build an eBUS-KNX bridge
 * [user authentication](3.1.-TCP-client-commands#auth) via [ACL file](2.-Run#daemon-options) for access control to certain messages
 
## [Installation](1.-Build-and-install)
For installing and building ebusd from the sources, see here: [Build and install](1.-Build-and-install)

Major releases for Debian i386, amd64, and armhf (Raspberry Pi) will be supplied with installable package files. See the [latest release info](https://github.com/john30/ebusd/releases/latest) for downloading such a package.

For FreeBSD packages, see [freshports.org/comms/ebusd/](https://www.freshports.org/comms/ebusd/).

## [Running](2.-Run)
The command line options of ebusd are explained here: [Run](2.-Run)

## [Configuration](4.-Configuration)
The [configuration](4.-Configuration) of ebusd depends mainly on the sent/received messages and their structure. A lot of the bus communication was already identified for some Vaillant heat pumps and associated devices. These configuration files are maintained here: [ebusd-configuration](https://github.com/john30/ebusd-configuration).  
More information on how to write your own configuration files can be found here: [Configuration](4.-Configuration)

## [Clients and commands](3.-Clients-and-commands)
In order to read data from or send commands to eBUS devices with a running ebusd, you can either use a simple TCP client like "telnet" or "nc" (netcat) and connect to the local port on which ebusd is listening ([8888](2.-Run#daemon-options) by default), or you can use the ebusd provided client [ebusctl](5.-Tools#ebusctl). More information about the ebusd tools can be found here: [Tools](5.-Tools)

The documentation of the available commands offered by the ebusd TCP client interface is available here: [TCP client commands](3.1.-TCP-client-commands)

In addition to the command line style client interface, ebusd also supports an [HTTP port](3.2.-HTTP-client) serving the data in JSON format (read-only) as well as [MQTT publishing and subscription](3.3.-MQTT-client).

## [Integration](7.-Integrations)
See the [dedicated page for a list of possible integrations with other tools/frameworks](7.-Integrations).
