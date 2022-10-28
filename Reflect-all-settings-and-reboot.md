```
sudo systemctl stop wpa_supplicant
sudo systemctl disable wpa_supplicant
```

```
sudo systemctl restart dhcpcd
sudo systemctl enable rng-tools
sudo systemctl restart rng-tools
sudo systemctl enable hostapd
sudo systemctl restart hostapd
sudo systemctl enable isc-dhcp-server
sudo systemctl restart isc-dhcp-server
```

* Perhaps a restart of hostapd should make SSID: dronebird accessible.