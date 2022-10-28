# Stop wpa_supplicant

`sudo systemctl stop wpa_supplicant`
`sudo systemctl disable wpa_supplicant`

`pi@unvtportable:~ $ sudo systemctl stop wpa_supplicant`
`pi@unvtportable:~ $ sudo systemctl disable wpa_supplicant`
`Removed /etc/systemd/system/dbus-fi.w1.wpa_supplicant1.service.`
`Removed /etc/systemd/system/multi-user.target.wants/wpa_supplicant.service.`
`pi@unvtportable:~ $ `

![image](https://user-images.githubusercontent.com/51436920/198621309-b367952d-d37a-4960-9825-8d6dd199a29c.png)


# Change dhcpcd setting to static IP

## Basic strategy

* The fixed IP address 192.168.10.10 as UNVT Portable is set for the time being. It may be changed in the future.
* IPs to be assigned by DHCP are 192.168.10.5 - 192.168.10.200.


###Rewrite /etc/dhcpcd.conf with an editor.


`pi@unvtportable:/etc $ pwd`
`/etc`
`pi@unvtportable:/etc $ vi dhcpcd.conf `

`# UNVT Portable settings`
`# denyinterfaces wlan0`
`interface wlan0`
`static ip_address=192.168.10.10/24`

## please comment out #denyinterfaces wlan0!

