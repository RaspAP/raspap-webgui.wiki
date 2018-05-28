This has been written to address some frequently encountered issues among users of RaspAP-WebGUI.

* [My custom rc.local/networking configuration/wpa configuration is gone!](#custom)
* [How Do I Remove RaspAP-WebGUI?](#uninstall)
* [RaspAP control panel works but there is no WiFi after reboot](#nowifi)
* [AP is not visible or can't connect to SSID with the Pi Zero](#pizero)

### <a name="custom"></a>My custom rc.local/networking configuration/wpa configuration is gone!
Currently, RaspAP generates a few of its own files so that it starts with a known configuration. Your custom configurations haven't been lost however, they've been moved to the backups directory in `/etc/raspap/backups`.

Feel free to SSH in to restore those files to their rightful position, however, you may need to ensure that the RaspAP modifications are applied to your own custom configurations.


### <a name="uninstall"></a>How Do I Remove RaspAP-WebGUI?
We have provided an uninstall script to remove RaspAP Web GUI cleanly, and also restore any backups of your configuration that were created when RaspAP Web GUI was installed. The uninstall script is located in `/var/www/html/installers/uninstall.sh`.

### <a name="nowifi"></a>RaspAP control panel works but there is no WIFI after reboot
The problem is caused when another program tries to re-configure hostapd at startup (pi-hole is an example). What you need to do is create a shell script that tries to ping a device IP on your network. If it fails then you should stop/start hostapd.

```bash
#!/bin/bash

Blue='\033[0;34m'
Green='\033[0;32m'

if ping -c 1 10.3.141.254 &> /dev/null
then
 echo -e "${Green}Wifi Works Fine"
else
 echo -e "${blue}Restarting Wifi"
 service hostapd stop; service hostapd start
fi
```
save the file as `netfix` then follow these steps

```bash
sudo chmod +x netfix
sudo crontab -e
```
add the following line at the end of the file
```bash
@reboot /home/pi/netfix
```
**note:** replace `10.3.141.254` with a device IP on your network. (other than 10.3.141.1). The only downside of this method is that no matter the device is offline or unreachable, this script will execute at startup. But it's not that noticeable.

### <a name="pizero"></a>AP is not visible or can't connect to SSID with the Pi Zero
Extra steps are needed to configure the Pi Zero that are not provided by the RaspAP Quick Installer or manual setup instructions. [@hallard](https://github.com/hallard) has [documented the process](https://github.com/ch2i/LoraGW-Setup/blob/master/doc/AccessPoint.md) with Raspbian Stretch.
