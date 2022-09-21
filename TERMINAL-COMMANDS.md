**I will be listing some commands that can be used on both the Raspberry pi and the Trolley Controller Target PC to be able to troubleshoot serial connections.**

***

* turn on echo: `stty echo </dev/ttyS0`
* send commands and text: `echo hi > /dev/ttyS0
* See individual serial ports read and write access: `ls -la /dev/ttyS0`
* Auto configure serial ports(only on the Raspberry Pi): `setserial /dev/ttyS0 -v autoconfig`
* set serial port read and write permissions: `sudo chmod g+r  /dev/ttyS0`
* see all serial ports read and write permission: `ls -l /dev`
* see device active serial ports: `dmesg | grep tty`
* see serial port rx and tx: `sudo cat /proc/tty/driver/serial`
* read from the serial port: `cat /dev/ttyS0`
* see serial port port settings: stty -a < /dev/ttyS0`
* add users to the dialout group: `sudo adduser 'pi/root' dialout`
* change/set the serial port baud rate in the terminal: `stty 9600 < /dev/ttyS0` or `stty 9600 -F /dev/ttyS0`

