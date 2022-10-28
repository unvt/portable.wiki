# Stop wpa_supplicant

```
sudo systemctl stop wpa_supplicant
sudo systemctl disable wpa_supplicant
```

```
pi@unvtportable:~ $ sudo systemctl stop wpa_supplicant
pi@unvtportable:~ $ sudo systemctl disable wpa_supplicant
Removed /etc/systemd/system/dbus-fi.w1.wpa_supplicant1.service.
Removed /etc/systemd/system/multi-user.target.wants/wpa_supplicant.service.
pi@unvtportable:~ $ 
```

![image](https://user-images.githubusercontent.com/51436920/198621309-b367952d-d37a-4960-9825-8d6dd199a29c.png)


# Change dhcpcd setting to static IP

## Basic strategy

* The fixed IP address 192.168.10.10 as UNVT Portable is set for the time being. It may be changed in the future.
* IPs to be assigned by DHCP are 192.168.10.5 - 192.168.10.200.


### Rewrite /etc/dhcpcd.conf with an editor.


```
pi@unvtportable:/etc $ pwd
/etc
pi@unvtportable:/etc $ vi dhcpcd.conf 
```

```
# UNVT Portable settings
# denyinterfaces wlan0
interface wlan0
static ip_address=192.168.10.10/24
```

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

```
interface=wlan0
driver=nl80211
hw_mode=g
channel=3
ssid=dronebird
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_passphrase=dronebird
rsn_pairwise=CCMP
```

![image](https://user-images.githubusercontent.com/51436920/198626421-5309fd6a-6777-4aa9-9089-c263c290d381.png)

↑ up For vi editor

## Edit /etc/default/hostapd to read hostapd.conf when running hostapd as a daemon

`DAEMON_CONF="/etc/hostapd/hostapd.conf"`

![image](https://user-images.githubusercontent.com/51436920/198628251-6f30fb69-3031-4b16-881f-268fc1f118e0.png)

![image](https://user-images.githubusercontent.com/51436920/198628289-10766c3d-4839-40d6-af76-490020dbe9d8.png)


## Enable Daemon


```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl start hostapd
```

```
pi@unvtportable:/etc/default $ sudo systemctl unmask hostapd
Removed /etc/systemd/system/hostapd.service.
pi@unvtportable:/etc/default $ sudo systemctl enable hostapd
Synchronizing state of hostapd.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable hostapd
pi@unvtportable:/etc/default $ sudo systemctl start hostapd
pi@unvtportable:/etc/default $ 
```

![image](https://user-images.githubusercontent.com/51436920/198629173-2c213296-a6c8-4845-9983-57f015ed9284.png)

## Configuration of isc-dhcp-server
* IPs to be assigned by DHCP are 192.168.10.5 - 192.168.10.200.
Edit /etc/dhcp/dhcpd.conf.

subnet 192.168.10.0 netmask 255.255.255.0 {
  range 192.168.10.5 192.168.10.200;
  option broadcast-address 192.168.10.255;
  default-lease-time 600;
  max-lease-time 7200;
}

pi@unvtportable:/etc/dhcp $ pwd
/etc/dhcp
pi@unvtportable:/etc/dhcp $ sudo vi dhcpd.conf 
pi@unvtportable:/etc/dhcp $ 

![image](https://user-images.githubusercontent.com/51436920/198629826-4cda3139-d894-4fd6-8cea-b7f5fb10d613.png)

## Start Daemon

```sudo systemctl enable isc-dhcp-server
sudo systemctl restart isc-dhcp-server```

```pi@unvtportable:/etc/dhcp $ sudo systemctl enable isc-dhcp-server
isc-dhcp-server.service is not a native service, redirecting to systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable isc-dhcp-server
pi@unvtportable:/etc/dhcp $ sudo systemctl restart isc-dhcp-server
Job for isc-dhcp-server.service failed because the control process exited with error code.
See "systemctl status isc-dhcp-server.service" and "journalctl -xe" for details.
pi@unvtportable:/etc/dhcp $ ```


<img width="559" alt="149605523-1ef11e98-6e50-4100-89d9-39a22f7f8928" src="https://user-images.githubusercontent.com/51436920/198634693-1475536c-5d19-4b6a-8e14-faf046fd8ae9.png">

