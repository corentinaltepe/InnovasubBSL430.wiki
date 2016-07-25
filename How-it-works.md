_HIDusb_ class uses the _HidLibrary_ and handles the connection/reconnection automatically. It handles the reads/writes automatically.

_FirmwareUdpater_ class makes the firmware update automatic by running in a background runner. It first talks to the flash BSL, sends a default password (0xFF, .., 0xFF) which generates a mass erase, loads the full BSL in RAM, and finally loads the new firwmare to the flash memory.

All contributions to enhance this code are welcome.