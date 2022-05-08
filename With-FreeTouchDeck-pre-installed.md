## If you bought your ESP32 TouchDown with FreeTouchDeck pre-installed ##

On Tindie you have the option to have the lasted version of FreeTouchDeck ([https://github.com/DustinWatts/FreeTouchDeck](https://github.com/DustinWatts/FreeTouchDeck)) pre-installed. **The configurator uses WiFi only when in configuration mode. If there is no SSID of password provided, FreeTouchDeck will create one to which you can connect.**

You can setup the FreeTouchDeck to use your SSID. You can do this in the configurator. 

I wish to do this by using serial, there are a few command you can send:

`setssid <SSID>`

`setpassword <PASSWORD>`

`setwifimode <WIFI_STA> or <WIFI_AP>`

The serial connection on FreeTouchDeck uses a baud rate of **115200** (screenshots show the old BAUD rate). Also make sure line endings are set to **"No line ending"**

Once FreeTouchDeck is booted the serial monitor will look something like this:
![After boot](http://www.dustinwatts.nl/ESP32-TouchDown/after_boot.png)
To set your WiFi SSID you type for example `setssid mywifissid`, hit enter, and the output will show that the SSID is set:
![After boot](http://www.dustinwatts.nl/ESP32-TouchDown/setssid.png)
To set the password you type for example `setpassword mysecretpassword`, hit enter, and the output will show that the Password is set:
![After boot](http://www.dustinwatts.nl/ESP32-TouchDown/setpassword.png)
By default, the WiFi mode is Station. Meaning it will connect your WiFi network. You can also change the WiFi mode and have FreeTouchDeck set up it's own Access Point to which you then can connect. To do this, choose a network SSID and password and set them like shown above. After this step you can change the mode by typing `setwifimode WIFI_AP`, hit enter and the output now shows that the WiFi mode is now Access Point. In this case the AP will have the SSID _mywifissid_ with password _mysecretpassword_:
![After boot](http://www.dustinwatts.nl/ESP32-TouchDown/wifi_mode.png)

That's it! You are done. Your WiFi is now configured and you can use the configurator to customize your FreeTouchDeck!

