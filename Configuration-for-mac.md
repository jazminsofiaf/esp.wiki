We recomend use docker image esprs/espflash from dockerhub
Inside the image you can use cargo-espflash to flash the device

`cargo espflash [--board-info] [--ram] [--release] [--example EXAMPLE] [--chip {esp32,esp8266}] [--tool {{cargo,xargo,xbuild}}] <serial>`

for example
`$ cargo espflash --release --example=blinky /dev/ttyUSB0`


1. Stop docker machine `docker-machine stop`

2. Connect your device and make sure it apear in /dev/tty.* or /dev/cu.*
`ls /dev/tty.* | grep usbserial`

3. start docker machine default image
`docker-machine start`

4. Add the divise in Virtual Box interface configuration

5. Tell docker to use the default image configured in Virtual Box
`eval "$(docker-machine env default)"`

6. Delete old container with name
docker rm prueba_espflash

7. enter the container in interactive mode
`docker run  --name prueba_espflash -it --entrypoint /bin/bash -v "/Users/jazminferreiro/esp32/esp32-hal.git:/espflash" --privileged --device=/dev/tty.usbserial-0001 esprs/espflash`

8. once inside make sure the usb0 divide exist inside directory /dev/ttyUSB0, which indicates the device is recognized
`ls /dev/ | grep USB`

9. inside the container, run the command to flash an example (in this case logger): 
`cargo espflash --chip=esp32  --example=logger --features="xtensa-lx-rt/lx6,xtensa-lx/lx6,esp32-hal" /dev/ttyUSB0`
