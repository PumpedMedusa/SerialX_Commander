An Android serial terminal for testing and monitoring RS232 / RS485 devices. It opens and saves .ptp project files, talks to WiFi-to-RS485 bridges over the network, and to USB UART adapters over USB OTG.

Built for engineers who keep their send commands in project files and want them in their pocket: on site, on a ladder, next to the panel.

Features
Opens .ptp project files: send commands, names, hex data, checksum settings and the bridge IP:port come across. Tap a .ptp in any file manager, or use the folder button.
Saves .ptp project files. A file opened and saved without changes is written back byte for byte the same.
Portrait layout: communication panel on top (TX and RX), command list below.
Data in four formats: view and enter data as ASCII, HEX, Decimal or Binary. Show any combination at the same time. Switching a field's format converts what is in it.
Edit and rename everything: add, rename, edit and delete send commands on the phone.
Checksums: CRC-MODBUS L, CRC-MODBUS H, XOR, SUM8. The last bytes of the data are placeholders that get replaced when you send, exactly as the .ptp files expect. A preview shows the bytes that will really go out.
Receive patterns: counters for patterns found in the incoming stream, with an optional automatic "answer" command.
Periodic send: repeat a command every N milliseconds.
Proper message framing: incoming bytes are buffered and shown as one entry per message, not one entry per chunk the serial driver hands over (see Received data framing).
Communication log export to a text file, with TX/RX byte counters.
Connections
Type	Use it for
TCP Client	WiFi-to-RS485 / serial-to-ethernet bridge (for example 192.168.4.1:8899)
TCP Server	Device that connects to the phone
UDP	Bridges that talk UDP
USB UART	RS232 or TTL-to-USB adapters on a USB OTG port (CP210x, CH34x, FTDI, PL2303, CDC/ACM)

Baud rate (presets or custom), data bits, parity and stop bits are set in the connection dialog (gear icon).

WiFi bridges: the serial speed of a bridge is set on the bridge itself (its web page or config tool). The baud rate in this app is kept with the project, but it is only applied on the wire for USB UART.

Install
Open the Releases page of this repository.
Download the latest .apk on your phone.
Open it and allow Install unknown apps for your browser or file manager when Android asks.

Requires Android 7.0 (API 24) or newer. For USB you need a phone with USB OTG and an OTG cable.
