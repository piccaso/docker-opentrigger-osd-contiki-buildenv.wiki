```sh
git clone --recursive https://github.com/osdomotics/osd-contiki

# if you have problems with the osd version, try some branches
# from https://github.com/piccaso/osd-contiki/wiki

# connect your device and find out the name (dmesg/etc)
docker run --rm -it --device /dev/ttyUSB0 -v $PWD/osd-contiki:/src 0xff/opentrigger-osd-contiki-buildenv

# inside the container

# button firmware
cd /src/examples/osd/opentrigger-board
make TARGET=osd-merkur-256 clean
make TARGET=osd-merkur-256 AVRDUDE_PORT=/dev/ttyUSB0 flash

# router firmware
cd /src/examples/osd/rpl-border-router
make TARGET=osd-merkur-256 clean
make TARGET=osd-merkur-256 AVRDUDE_PORT=/dev/ttyUSB0 flash
```