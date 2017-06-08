It does seem to be possible to successfully use the Raspberry Pi's primary (PL011) UART to communicate with eBus, at least with my boiler (Vaillant ecoFIT pure).

The issue appears to be that the UART adds 15-18ms latency when transmitting. This doesn't seem to be affected by Linux's `low_latency` option which you can set with `setserial`. I haven't had time to check if this latency brings the protocol out of spec, but it does work reliably with my equipment.

The hardware in this case is a Pi Zero W, although the Pi3 shares the same hardware. First disable bluetooth and enable the main UART in `/boot/config.txt`, then reboot:
```
dtoverlay=pi3-disable-bt
enable_uart=1
```

Secondly, tell ebusd to wait for an extra 20ms by adding the `--latency=20000` option into `/etc/default/ebusd`, and change the serial device to `/dev/ttyAMA0`.

For more details on using the GPIO UART and pin layout, see the following links:
- https://www.raspberrypi.org/documentation/configuration/uart.md
- https://www.raspberrypi.org/documentation/usage/gpio/README.md
- https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/README.md