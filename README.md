# Luciferin (proper headless serial fork)

This is a fork of Firefly Luciferin which supports a proper headless mode and outputs on a serial device in this mode instead of needing a wifi device.
See https://github.com/sblantipodi/firefly_luciferin for details on setup of luciferin in itself.
You will need to create a configuration file using the normal firefly luciferin to transfer over, target device support is only 64-bit ARM devices (e.g. raspberry pi 4).

Features vs original code base:

- Serial output support
- No wifi output support
- Vastly lower latency (~0.1 second vs ~0.5 seconds)
- Vastly lower CPU usage (~70% vs 387% on raspberry pi 4 with 4 cores)
- Lower memory usage
- No audio support
- No "mcp" support
- No web server support
- No full firmware support

TODO list:

- Remove support for garbage esp32
- Add support for outputting to adalight clone (Zephyr) firmware https://github.com/thedjnK/adalight_rgb
- Prevent waste of time LED updates when the data is exactly the same
