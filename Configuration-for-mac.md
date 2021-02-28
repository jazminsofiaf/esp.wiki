apagamos la imagen default
1. `docker-machine stop`

2. Conectamos nuestro dispositivo, y nos aseguramos que aparezca en /dev
`ls /dev/ | grep usbserial`

3. prendemos la imagen default
`docker-machine start`

4. le agregamos los devices en la ui de Virtual Box

5. le decimos a docker que use de deamon la imagen default que configuramos
`eval "$(docker-machine env default)"`

6. borramos los containers con el mismo nombre
docker rm prueba_espflash

7. entramos al container de forma interactiva
`docker run  --name prueba_espflash -it --entrypoint /bin/bash -v "/Users/jazminferreiro/esp32/esp32-hal.git:/espflash" --privileged --device=/dev/tty.usbserial-0001 esprs/espflash`

8. una vez dentro nos aseguramos que exista el directorio /dev/ttyUSB0 lo cual indica que reconoció nuestro device
`ls /dev/ | grep USB`

9. dentro del container corremos el comando para grabar el ejemplo de blinky2: 
`cargo espflash --chip=esp32  --example=blinky2 --features="xtensa-lx-rt/lx6,xtensa-lx/lx6,esp32-hal" /dev/ttyUSB0`
