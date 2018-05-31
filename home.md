Welcome to the esp8266 wiki!


# Mac driver download

http://www.wch.cn/download/CH341SER_MAC_ZIP.html




# download

[Download the Arduino IDE](https://www.arduino.cc/en/Main/Software)

# arduino setup

**file > Preferences**


![](https://cdn.sparkfun.com/assets/learn_tutorials/3/6/5/arduino-board-manager-link.png)

url

```http://arduino.esp8266.com/stable/package_esp8266com_index.json```


**Tools > Boards > Boards Manager**

![](https://cdn.sparkfun.com/assets/learn_tutorials/3/6/5/arduino-board-install.png)


**open blink.ino**


[Setup guide from esp8266](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/installing-the-esp8266-arduino-addon)







### Compiling the source with Arduino

**0** Download the source code of this project.

**1** Install [Arduino](https://www.arduino.cc/en/Main/Software) and open it.

**2** Go to `File` > `Preferences`

**3** Add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` to the Additional Boards Manager URLs. (source: https://github.com/esp8266/Arduino)

**4** Go to `Tools` > `Board` > `Boards Manager`

**5** Type in `esp8266`

**6** Select version `2.0.0` and click on `Install` (**must be version 2.0.0!**)

![screenshot of arduino, selecting the right version](https://raw.githubusercontent.com/spacehuhn/esp8266_deauther/master/screenshots/arduino_screenshot_1.JPG)

**7** Go to `File` > `Preferences`

**8** Open the folder path under `More preferences can be edited directly in the file`

![screenshot of arduino, opening folder path](https://raw.githubusercontent.com/spacehuhn/esp8266_deauther/master/screenshots/arduino_screenshot_2.JPG)

**9** Go to `packages` > `esp8266` > `hardware` > `esp8266` > `2.0.0` > `tools` > `sdk` > `include`
In arch folder was under 
``` ~/.arduino15/..... ```


**10** Open `user_interface.h` with a text editor

**11** Scroll down and before `#endif` add following lines:

```
typedef void (*freedom_outside_cb_t)(uint8 status);
int wifi_register_send_pkt_freedom_cb(freedom_outside_cb_t cb);
void wifi_unregister_send_pkt_freedom_cb(void);
int wifi_send_pkt_freedom(uint8 *buf, int len, bool sys_seq);
```  

![screenshot of notepad, copy paste the right code](https://raw.githubusercontent.com/spacehuhn/esp8266_deauther/master/screenshots/notepad_screenshot_1.JPG)

**don't forget to save!**  

**12** Save this files
https://raw.githubusercontent.com/spacehuhn/esp8266_deauther/master/sdk_fix/ESP8266WiFi.cpp
https://raw.githubusercontent.com/spacehuhn/esp8266_deauther/master/sdk_fix/ESP8266WiFi.h

**13** Copy ESP8266Wi-Fi.cpp and ESP8266Wi-Fi.h

**14** Paste these files here `packages` > `esp8266` > `hardware` > `esp8266` > `2.0.0` > `libraries` > `ESP8266WiFi` > `src`

**15** Open by example `esp8266_deauther` > `esp8266_deauther.ino` in Arduino

**16** Select your ESP8266 board at `Tools` > `Board` and the right port at `Tools` > `Port`  
If no port shows up you may have to reinstall the drivers.

**17** Depending on your board you may have to adjust the `Tools` > `Board` > `Flash Frequency` and the `Tools` > `Board` > `Flash Size`. I use a `160MHz` flash frequency and a `4M (3M SPIFFS)` flash size.

**18** Upload!


Original from: https://github.com/spacehuhn/esp8266_deauther/blob/master/README.md






# Test display

https://diyprojects.io/shield-oled-wemos-d1-mini-ssd1306-64x48-pixels-review-esp-easy-adafruit_ssd1306/#.Whxxj7ynGV4



Install lib: 
sparkfun micro oled breakout





https://github.com/wemos/D1_mini_Examples/blob/master/examples/04.Shields/OLED_Shield/Use_SparkFun_Library/OLED_DrawBitmap_with_SparkFun/OLED_DrawBitmap_with_SparkFun.ino





# WS2812 Wemos D1 mini

Adafruit Neopixel lib install.

http://www.esp8266learning.com/wemos-mini-ws2812b-example-2.php