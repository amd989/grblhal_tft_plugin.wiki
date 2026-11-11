# Network and WebUI

## Network status

With `WIFI_ENABLE` (or `ETHERNET_ENABLE`) the status bar shows a Wi-Fi symbol for the first interface: white while connected, gray and struck through while down. While connected, Jog shows the IP address in the status bar. The Tools tab shows the hostname, the interface and the IP address.

Wi-Fi joins about 4 s after a reset, so the symbol is struck through briefly after the boot screen.

Set the network with `$74=<SSID>` and `$75=<password>`, then reset.

> **Build fix:** the ESP32 driver's `platformio.ini` defines `NETWORK_STA_HOSTNAME` unquoted, which breaks the build once Wi-Fi is enabled. Comment that line out or quote the value.

## WebUI and mDNS

These are grblHAL driver options, not part of this plugin, but they were tested on the DLC32 alongside the TFT.

- **WebUI:** `WEBUI_ENABLE 3` in `my_machine.h` adds ESP3D-WebUI v3. Put its `index.html.gz` ([ESP3D-WEBUI 3.0, dist/CNC/GRBLHal](https://github.com/luc-github/ESP3D-WEBUI/tree/3.0/dist/CNC/GRBLHal)) on the SD card as `/www/index.html.gz`. Free memory drops to about 84 KB.
- **mDNS:** add `-DMDNS_ENABLE=1` to the build flags in `platformio.ini` (not `my_machine.h`). The board then answers as `grblhal.local`.
- **Services:** `$70=47` enables telnet, websocket, HTTP, FTP and mDNS.
- **Ports:** `$326` is the HTTP port (80) and `$327` the websocket port (81). With both on 80 the websocket daemon answers every page with 400 Bad Request.
- **FTP:** grblHAL's FTP server cannot change directory. Store with a full path, for example `STOR /www/index.html.gz`.

The WebUI, telnet and USB share one command stream: the last one to connect takes it over.

## Host badge

A small monitor next to the Wi-Fi symbol shows that a PC is talking to the machine:

- **WebUI or telnet:** while one is connected, since grblHAL hands it the command stream.
- **USB senders** like CNCjs: while they poll for status (`?`), which they do several times a second. It goes out 3 s after the last poll.

The board cannot tell an idle USB connection from none: a program that opened the port but does not poll shows no badge. CNCjs starts polling only after it sees grblHAL's startup message, so if the board was reset or reflashed while CNCjs held the port, close and open the port in CNCjs (or press its Reset). With automatic status reports on (`$481` above 0) the badge stays on.
