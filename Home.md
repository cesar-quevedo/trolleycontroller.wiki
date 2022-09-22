# **IMPORTANT INFOMATION:**

***

* Don't remove any imports because then the GUI will not work

* If this GUI is uploaded to a new device, the device will need to have CustomTkinter and serial installed(see README for more information)
* `self.attributes('-fullscreen', True)` makes the screen full-screen(removes black bars/taskbar). When you're finished programming, enable it; otherwise, disable it and enable `self.state('zoomed')`. What this does is that it maximizes the screen but still has a taskbar, which makes it easier to edit and run code. When done programming, only disable the FIRST  `self.state('zoomed')`
* Because each device has a different screen resolution (for example, 1920x1080), every frame, label, widget, and so on with width = 2000, height = 960 would most likely need to be changed in order for this GUI to fit on the screen. 
  `ser.port = 'COM1'
   ser.baudrate = 9600
   ser.bytesize = serial.EIGHTBITS
   ser.parity = serial.PARITY_NONE
   ser.xonxoff = 1
   ser.rtscts = 0
   ser.dsrdtr = 0
   ser.stopbits = 1`
This setting is different from device to device, so change it if needed. Serial ports on the Raspberry Pi include `/dev/ttyS0`, `/dev/ttyAMA0`, and `/dev/tty1`.
* There's a lot of `out = ser.readline().decode('utf-8', 'ignore').strip()` `print(str(out))` because it reads data faster and makes everything run more smoothly
* If the GUI is uploaded to another device,`ImageTk.PhotoImage(Image.open("path name")` must be changed. Don't have to change it on the Raspberry pi.
* Enable all the `#self.---.configure(state=customtkinter.NORMAL)` and `#self.---.configure(state=customtkinter.DISABLED)` when done programming. I did this because it made it easier for me to edit and run code because I didn't had to wait for the serial to connect to be able to see the changes I made.
***
# **USEFUL TERMINAL COMMANDS:**
I will be listing some commands that can be used on both the Raspberry pi and the Trolley Controller Target PC to be able to troubleshoot serial connections.
* turn on echo: `stty echo </dev/ttyS0`
* send commands and text: `echo hi > /dev/ttyS0
* See individual serial ports read and write access: `ls -la /dev/ttyS0`
* Auto configure serial ports(only on the Raspberry Pi): `setserial /dev/ttyS0 -v autoconfig`
* set serial port read and write permissions: `sudo chmod g+rw  /dev/ttyS0`
* set serial port read and write permissions: `sudo chmod ugog+rwx  /dev/ttyS0`
* see all serial ports read and write permission: `ls -l /dev`
* see device active serial ports: `dmesg | grep tty`
* see serial port rx and tx: `sudo cat /proc/tty/driver/serial`
* read from the serialissions: `sudo chmod g+rw  /dev/ttyS0`
* Give everyone serial port read and write permissions: `sudo chmod ugo+rwx  /dev/ttyS0`
* see all serial ports read and write permission: `ls -l /dev`
* see device active serial ports: `dmesg | grep tty`
* see serial port rx and tx: `sudo cat /proc/tty/driver/serial`
* read from the serial port: `cat -v < /dev/ttyS0`
* port: `cat -v < /dev/ttyS0`
* read from the serial port: `cat -v > /dev/ttyS0`
* see serial port port settings: `stty -a < /dev/ttyS0`
* add users to the dialout group: `sudo adduser 'pi/root' dialout`
* change/set the serial port baud rate in the terminal: `stty 9600 < /dev/ttyS0` or `stty 9600 -F /dev/ttyS0`