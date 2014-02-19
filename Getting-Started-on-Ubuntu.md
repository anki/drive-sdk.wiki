These instructions have been tested for Ubuntu Desktop 12.04 (64-bit) and Ubuntu Desktop 13.10 (64-bit).  Other versions may work as well.

## Install dependencies
From Ubuntu 12.04 (64-bit)
```bash
$ sudo apt-get install cmake \
                       curl \
                       git \
                       g++ \
                       libbluetooth-dev \
                       libreadline-dev \
                       libical-dev \
                       libglib2.0-dev \
                       libdbus-glib-1-dev \
                       libudev-dev
```
From a fresh Ubuntu 13.10 (64-bit)
```bash
sudo apt-get install cmake \
                       curl \
                       git \
                       cmake \
                       bluez \
                       build-essential \
                       libdbus-1-dev \
                       libglib2.0-dev \
                       libgudev-1.0-0 \
                       libgudev-1.0-0:i386 \
                       libudev1 libudev1:i386 \
                       udev \
                       libudev-dev \
                       libical-dev \
                       libreadline6-dev libtinfo-dev 
```
## Download and compile BlueZ
Make an Anki folder for your dev needs :-)
```bash
$ mkdir ~/anki && cd ~/anki
```
The next step is to compile BlueZ. One option is to "sudo apt-get source bluez". On Ubuntu 13.10, this gets the source code for BlueZ v4.1015 -- however this doesn't work because ANKI needs a later version of bluez. Version 5.13 has been tested with Ubuntu 12.04 and 5.14 has been tested with Ubuntu 13.10

For Ubuntu 64-bit 12.04 (This should also work on 64-bit Ubuntu 13.10, but hasn't been explicitly checked):
```bash
$ curl https://www.kernel.org/pub/linux/bluetooth/bluez-5.13.tar.gz | tar -zxf -
$ cd bluez-5.13
$ ./configure --disable-systemd
$ make
```
For Ubuntu 13.10 (64-bit). This has been explicitly checked.
```bash
$ wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.14.tar.xz
$ tar -xvf bluez-5.14.tar.xz
$ cd bluez-5.14
$ ./configure --disable-systemd
$ make
```
## Fetch and compile Anki Drive SDK
```bash
$ cd ~/anki
$ git clone https://github.com/anki/drive-sdk.git
$ cd drive-sdk
$ mkdir build && cd build
$ export BLUEZ_ROOT=~/anki/bluez-5.13  ## if you used BlueZ 5.13
$ # export BLUEZ_ROOT=~/anki/bluez-5.14   ## if you used BlueZ 5.14
$ cmake .. -DBUILD_EXAMPLES=ON
$ make
$ ./test/Test
```

## Bring up a Bluetooth adapter
1. Obtain a suitable USB Bluetooth adapter like the [Orico BTA-402](http://www.amazon.com/gp/product/B00AKO7XOW/ref=oh_details_o01_s00_i00?ie=UTF8&psc=1) 
2. Plug in the adapter and verify it is properly loaded by using lsusb

        $ lsusb
        Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
        Bus 002 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
        Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
        Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
        Bus 002 Device 002: ID 0a12:0001 Cambridge Silicon Radio, Ltd Bluetooth Dongle (HCI mode)
3.  Enable the adapter with hciconfig

        $ sudo hciconfig hci0 up

## Test out the example apps
Pull out Boson and Kourai from the Anki Drive Starter Kit and turn them on by pressing the little button on the bottom of each car.

1.  Scan for them with the vehicle-scan example app

        $ sudo ~/anki/drive-sdk/build/examples/vehicle-scan/vehicle-scan
        LE Scan ...
        DF:FA:7F:89:61:D2 Drive [v2120] (Boson 1e00)
        F0:9C:17:98:F8:E8 Drive [v2120] (Kourai 10b3)
2.  Make Boson's tail light flash a pattern with the vehicle-tool example app

        $ sudo ~/anki/drive-sdk/build/examples/vehicle-tool/vehicle-tool --adapter=hci0 --device=DF:FA:7F:89:61:D2
        [DF:FA:7F:89:61:D2][LE]> connect
        Attempting to connect to DF:FA:7F:89:61:D2
        Connection successful
        Starting handle: 0x0009 Ending handle: 0xffff
        [handle: 0x000a, char properties: 0x0e, char value handle: 0x000b]
        [handle: 0x000c, char properties: 0x12, char value handle: 0x000d]
        [DF:FA:7F:89:61:D2][LE]> get-version
        [read] VERSION_RESPONSE: 0x2120
        [DF:FA:7F:89:61:D2][LE]> ping
        [read] PING_RESPONSE
        [DF:FA:7F:89:61:D2][LE]> set-lights-pattern TAIL FLASH 1 6 10
        [DF:FA:7F:89:61:D2][LE]> vehicle-disconnect
        [DF:FA:7F:89:61:D2][LE]> exit 
