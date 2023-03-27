Requirements:

- ESP8266 board
- Micro-USB cable
- Computer (Windows)

### Flashing the Wi-PWN binary 

1. [Download](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) the latest Wi-PWN binary.

2. Install the appropriate [driver](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) for your board (Install both if you are unsure).

3. Download the [nodemcu-flasher](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip). (Alternatively you can use the official [esptool](https://github.com/espressif/esptool))

3. Connect your ESP8266 board and open the `NodeMCU Flasher`
4. Go to the `Config` tab and click on the gear icon in the first entry.
6. Browse for the `.bin` file you just downloaded and click open.
7. Go to the `Operation` tab and click the <kbd>Flash(F)</kbd> button.

<br>

### Drivers

|CP210x|CH34x|
|:---:|:---:|
| [Drivers](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) | [Drivers](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) |
|<img src="https://raw.githubusercontent.com/samdenty99/Wi-PWN/master/drivers/CP210x-board.png" height="200px">|<img src="https://raw.githubusercontent.com/samdenty99/Wi-PWN/master/drivers/CH34x-board.png" height="200px">|