Intro
=====

The DAQ unit collects data from the sensors, and stores them on a MicroSD
card. The card is also used to store a configuration file in the root directory
called `CONFIG` with the following default content:

```
SSID=sst
PSK=changemeplease
NTP_SERVER=pool.ntp.org
SST_SERVER=sst.sghctoma.com
SST_SERVER_PORT=557
```

These default values are also used when the configuration file does not exist.

When started, the display will show a status page with

 - the current time (UTC),
 - battery status,
 - sensor indicators.

![daq unit](pics/daq.jpg) 
 
A ***long press of the right button*** will initiate a time synchronization with
the time server specified as `NTP_SERVER`. This is done via a WiFi connection
for which the network name and password are specified in the config file as
well (`SSID` and `PSK`).

A ***short left press*** will start a session, during which the display will show
which of the two sensors are available (e.g. "`REC:F|S`" for both, "`REC:F|.`" for
fork only). A second ***short left press*** will end the session.

A ***long left press*** will synchronize time first, than try to upload all not
yet uploaded sessions to the server specified by `SST_SERVER` and `SST_SERVER_PORT`
(default values are my own server). During this, the display will show the total
number of files to upload, which of them is currently being processed, and how
many sessions failed to import. This status page remains for 3 seconds after
upload is finished.

A ***short right press*** will send the unit to a low-energy sleep mode, from
which another ***short right press*** wakes it up.

If the unit is connected to a computer via USB, it will act as a mass storage
device, and gives read-write access to the content of the MicroSD card. During
this, the display will show "`MSC MODE`".

Building the hardware
=====================

TODO

Components list:

 - Raspberry Pi Pico W
 - SSD1306 OLED display (I2C by default, can be configured for SPI)
 - MicroSD card reader (SDIO by default, can be configured for SPI)
 - DS3231 RTC unit (I2C)
 - 2 AS5600 magnetic rotary encoders
 - A battery charger unit (based on e.g. TP4056)
 - Battery (I'm using a 18350 lithium-ion battery)
 - A P-channel MOSFET (DMG2305UX recommended by Raspberry)
 - Two push buttons
 - One switch (to cut main power)

![schematic](pics/schematic.png)

Building the firmware
=====================

Linux
-----

To build the firmware, first you need to [set up the Pico C SDK](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf)
(Chapter 2.), than download and unpack the sources:

```
$ wget https://github.com/sghctoma/sst/releases/download/v0.2.0-alpha/firmware-src.zip -O ~/firmware-src.zip
$ cd ~/
$ unzip firmware-src.zip
```

If you have made changes to the default schematic, you need to adjust GPIOs in
`~/firmware/pico-w/include/hardware_config.h` accordingly, than you can build the
firmware:

```
$ mkdir ~/firmware/build
$ cd ~/firmware/build
$ cmake ..
$ make -j4
```

The firmware is built for I2C displays and SDIO MicroSD card readers by default.
They can be changed to SPI by passing the `-DDISP_PROTO=SPI` and / or the
`-DSPI_MICROSD=1` arguments to `cmake`.

When it's done, you can upload the firmware with the following command:

```
$ sudo picotool load ~/firmware/pico-w/build/sufni-suspension-telemetry.uf2
```

Windows
-------

TODO