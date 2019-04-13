This has been written to address some frequently encountered issues among users of RaspAP.

* [My custom rc.local/networking configuration/wpa configuration is gone!](#custom)
* [How do I remove RaspAP?](#uninstall)
* [What are the steps to upgrade RaspAP?](#upgrade)
* [RaspAP control panel works but there is no WiFi after reboot](#nowifi)
* [How do I integrate RaspAP with Pi-hole?](#pihole)
* [Can I configure RaspAP to work with a captive portal?](#captive)
* [Why can't I access wireless mode 'N' (802.11n)?](#wireless-mode)
* [How do I prepare the SD card to connect to WiFi in headless mode?](#headless-mode)
* [Can I use wlan0 and wlan1 rather than eth0 for my AP?](#interfaces)

### <a name="custom"></a>My custom rc.local/networking configuration/wpa configuration is gone!
Currently, RaspAP generates a few of its own files so that it starts with a known configuration. Your custom configurations haven't been lost however, they've been moved to the backups directory in `/etc/raspap/backups`.

Feel free to SSH in to restore those files to their rightful position, however, you may need to ensure that the RaspAP modifications are applied to your own custom configurations.

### <a name="uninstall"></a>How do I remove RaspAP?
We have provided an uninstall script to remove RaspAP cleanly, and also restore any backups of your configuration that were created when RaspAP was installed. The uninstall script is located in `/var/www/html/installers/uninstall.sh`.

### <a name="upgrade"></a>What are the steps to upgrade RaspAP?
Upgrading your current install to a **specific release** is very straightforward. For example, to upgrade to release [version 1.3.1](https://github.com/billz/raspap-webgui/releases/tag/1.3.1), enter the following in the RaspAP install folder (default location is `/var/www/html`):

```
sudo git fetch --tags
sudo git checkout tags/1.3.1
```
A tag is a pointer that isn't connected to the main development tree that git knows about. As a result, git will reply that you're in a 'detached HEAD' state. This isn't a big deal, it just means that you have a specific version of the code that isn't connected to the git tree.

Alternatively, if you want the latest **bleeding edge** commits from the master branch, use the following:

```
sudo git checkout master
sudo git pull origin master
```
Whichever method you choose (specific release or latest updates), your RaspAP configuration won't be changed.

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

### <a name="pihole"></a>How do I integrate RaspAP with Pi-hole?
[Pi-hole®](https://github.com/pi-hole/pi-hole) is a popular RPi-based project that blocks ads network-wide by creating a DNS sinkhole. There have been several discussions around integrating RaspAP with Pi-hole, with the end goal of hosting a complete AP and ad-blocker on a single device. This is possible with a few modifications, essentially giving permission to Pi-Hole to manage `dnsmasq` leases. 

Follow these steps in the order below:

1. Install RaspAP
2. Install Pi-Hole
3. `sudo touch /var/lib/misc/dnsmasq.leases`
4. `sudo chown pihole:pihole /var/lib/misc/dnsmasq.leases`
4. Reboot manually or `sudo reboot`

([source](https://discourse.pi-hole.net/t/raspap-pihole/14739/7))

Please note: Pi-hole integration is not officially supported by this project. Therefore, bug reports will not be addressed. 

### <a name="captive"></a>Can I configure RaspAP to work with a captive portal?
Yes, the [nodogsplash project](https://github.com/nodogsplash/nodogsplash) works just fine with RaspAP and is recommended over other methods. No configuration changes are needed with raspap-webgui, however you will need to modify some default settings in the nodogsplash config. 

The nodogsplash `GatewayInterface` should be set to the interface RaspAP runs on (`wlan0` is used by the Quick Installer). You will also need to change the `GateWayAddress` to `10.3.141.1`. 

` sudo vim /etc/nodogsplash/nodogsplash.conf`

```# Parameter: GatewayInterface
# Default: NONE
#
# GatewayInterface is not autodetected, has no default, and must be set here.
# Set GatewayInterface to the interface on your router
# that is to be managed by Nodogsplash.
# Typically br-lan for the wired and wireless lan.
#
GatewayInterface wlan0
```

```
# Parameter: GatewayAddress
# Default: Discovered from GatewayInterface
#
# This should be autodetected on an OpenWRT system, but if not:
# Set GatewayAddress to the IP address of the router on
# the GatewayInterface.  This is the address that the Nodogsplash
# server listens on.
#
GatewayAddress 10.3.141.1
```

Give the nodogsplash service a kick:

`sudo systemctl restart nodogsplash`

...and verify that the service is running:

`sudo systemctl status nodogsplash`

```● nodogsplash.service - NoDogSplash Captive Portal
   Loaded: loaded (/lib/systemd/system/nodogsplash.service; enabled; vendor preset: enabled)
   Active: active (running) since Sat 2019-03-02 07:55:11 UTC; 11min ago
  Process: 3404 ExecStart=/usr/bin/nodogsplash -d 5 $OPTIONS (code=exited, status=0/SUCCESS)
 Main PID: 3405 (nodogsplash)
   CGroup: /system.slice/nodogsplash.service
           └─3405 /usr/bin/nodogsplash -d 5
```

Point your browser to http://10.3.141.1 and you should see the default nodogsplash page. 

![image](https://i.imgur.com/arTZmii.jpg)

### <a name="wireless-mode"></a>Why can't I access wireless mode 'N' (802.11n)?
On the **Configure hotspot** > **Security** tab, be sure to select CCMP for the Encryption Type. Save the settings and restart the hotspot. The wireless mode should be reported on clients as 802.11b/g/n.

```
RaspAP:
  PHY Mode:		802.11n
  Channel:		1
  Network Type:		Infrastructure
  Security:		WPA2 Personal
  Signal / Noise:	-49 dBm / -86 dBm
  Transmit Rate:	73
```

If using TKIP for encryption with WPA, you will be restricted to 54 Mb/s. This is because the IEEE 802.11n draft prohibits using high throughput with WEP or TKIP ciphers.

### <a name="headless-mode"></a>How do I prepare the SD card to connect to WiFi in headless mode?
Since [May 2016](https://www.raspberrypi.org/blog/another-update-raspbian/), Raspbian has been able to copy wifi details from `/boot/wpa_supplicant.conf` into `/etc/wpa_supplicant/wpa_supplicant.conf` to automatically configure wireless network access. 

An example `wpa_supplicant.conf` file is shown below. Replace the fields with your settings:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=your_ISO-3166_two-letter_country_code

network={
    ssid="my_SSID"
    psk="my_PSK"
    key_mgmt=WPA-PSK
}
```

### <a name="interfaces"></a>Can I use wlan0 and wlan1 rather than eth0 for my AP?
The short answer is yes. In this scenario, you may wish to use the built-in wlan0 interface with a USB wlan1 connection, rather than wired ethernet (eth0). This is partly supported by RaspAP, although you will need to make two small updates.

Changing the following setting in `includes/config.php` to `wlan1`:
```
define('RASPI_WIFI_CLIENT_INTERFACE', 'wlan1')
```

...add the following to `/etc/dhcpcd.conf`:
```
nohook wpa_supplicant
```
...and finally restart hostapd.
