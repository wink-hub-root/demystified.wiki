**These instructions are intended if you never set up your hub through the wink app**

Edit /database/wpa_supplicant (and create it if it doesn't exist).

Change it to the following:
```
ctrl_interface=/var/run/wpa_supplicant
update_config=1
ap_scan=1
fast_reauth=1

network={
        ssid="network-name"
        psk="network-key"
}
```

Then run the following commands:
```bash
touch /database/oauth
sync
reboot
```