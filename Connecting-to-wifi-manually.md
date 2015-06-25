**These instructions are intended if you never set up your hub through the wink app**

Edit /database/wpa_supplicant.conf (and create it if it doesn't exist).

Change it to the following (if your network uses a wpa key):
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

Then edit /etc/init.d/S31platform and comment these lines:
```
#       if [ ! -e /database/oauth ]; then
#           rm /database/wpa_supplicant.conf
#       fi
```

`sync` and `reboot`