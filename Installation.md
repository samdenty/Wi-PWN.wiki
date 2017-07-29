Requirements:

- ESP8266 board
- Micro-USB cable
- Computer (Windows)

### Flashing the Wi-PWN binary 

1. [Download](https://github.com/samdenty99/Wi-PWN/raw/master/arduino/Wi-PWN/Wi-PWN.ino.nodemcu.bin) the latest Wi-PWN binary.

2. Install the appropriate [driver](https://github.com/samdenty99/Wi-PWN/drivers) for your board (Install both if you are unsure).

3. Download the [nodemcu-flasher](https://github.com/samdenty99/Wi-PWN/raw/master/ESP8266Flasher.exe). (Alternatively you can use the official [esptool](https://github.com/espressif/esptool))

3. Connect your ESP8266 board and open the `NodeMCU Flasher`
4. Go to the `Config` tab and click on the gear icon in the first entry.
6. Browse for the `.bin` file you just downloaded and click open.
7. Go to the `Operation` tab and click the <kbd>Flash(F)</kbd> button.

<br>

<br>

### Drivers

|CP210x|CH34x|
|:---:|:---:|
| [Drivers](https://github.com/samdenty99/Wi-PWN/tree/master/drivers/CP210x) | [Drivers](https://github.com/samdenty99/Wi-PWN/tree/master/drivers/CH34x) |
|<img src="https://raw.githubusercontent.com/samdenty99/Wi-PWN/master/drivers/CP210x-board.png" height="200px">|<img src="https://raw.githubusercontent.com/samdenty99/Wi-PWN/master/drivers/CH34x-board.png" height="200px">|