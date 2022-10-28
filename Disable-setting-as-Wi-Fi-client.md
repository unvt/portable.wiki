# Stop wpa_supplicant

`sudo systemctl stop wpa_supplicant
sudo systemctl disable wpa_supplicant`

`pi@unvtportable:~ $ sudo systemctl stop wpa_supplicant
pi@unvtportable:~ $ sudo systemctl disable wpa_supplicant
Removed /etc/systemd/system/dbus-fi.w1.wpa_supplicant1.service.
Removed /etc/systemd/system/multi-user.target.wants/wpa_supplicant.service.
pi@unvtportable:~ $ `

![image](https://user-images.githubusercontent.com/51436920/198621309-b367952d-d37a-4960-9825-8d6dd199a29c.png)


# Change dhcpcd setting to static IP

## Basic strategy

* The fixed IP address 192.168.10.10 as UNVT Portable is set for the time being. It may be changed in the future.
* IPs to be assigned by DHCP are 192.168.10.5 - 192.168.10.200.


###Rewrite /etc/dhcpcd.conf with an editor.


`pi@unvtportable:/etc $ pwd
/etc
pi@unvtportable:/etc $ vi dhcpcd.conf `

`# UNVT Portable settings
# denyinterfaces wlan0
interface wlan0
static ip_address=192.168.10.10/24`

## please comment out #denyinterfaces wlan0 !

## Restart dhcpcd

`% sudo systemctl restart dhcpcd`

![image](https://user-images.githubusercontent.com/51436920/198624869-0656ddd6-fb51-48bc-9b2e-59b955fa8b24.png)


* After restarting dhcpcd, the terminal will be unresponsive, but you can launch another window and login with ssh to continue working.
## Configuration of hostapd
### Edit /etc/hostapd/hostapd.conf
* SSID is set to dronebird
* Password is also dronebird
* Note that you cannot save /etc/hostapd/hostapd.conf with a Permission Error unless you use the sudo command to write the new file.

`interface=wlan0`
`driver=nl80211`
`hw_mode=g`
`channel=3`
`ssid=dronebird`
`wpa=2`
`wpa_key_mgmt=WPA-PSK`
`wpa_passphrase=dronebird`
`rsn_pairwise=CCMP`

![image](https://user-images.githubusercontent.com/51436920/198626421-5309fd6a-6777-4aa9-9089-c263c290d381.png)

↑ up For vi editor

## Edit /etc/default/hostapd to read hostapd.conf when running hostapd as a daemon

`DAEMON_CONF="/etc/hostapd/hostapd.conf"`

![image](https://user-images.githubusercontent.com/51436920/198628251-6f30fb69-3031-4b16-881f-268fc1f118e0.png)

![image](https://user-images.githubusercontent.com/51436920/198628289-10766c3d-4839-40d6-af76-490020dbe9d8.png)


## Enable Daemon
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl start hostapd
