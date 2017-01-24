```sh
git clone https://github.com/osdomotics/osd-contiki # alternative: piccaso/osd-contiki
docker run --rm -it --device /dev/ttyUSB0 -v $PWD/osd-contiki:/src 0xff/opentrigger-osd-contiki-buildenv
# inside the container
cd /src/examples/osd/opentrigger-board
make TARGET=osd-merkur-256 clean
make TARGET=osd-merkur-256 AVRDUDE_PORT=/dev/ttyUSB0 flash
```