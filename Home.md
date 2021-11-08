Welcome to the rtl8821CU wiki!
```
sudo usb_modeswitch -KW -v 0bda -p 1a2b
```

```
sudo vim /lib/udev/rules.d/40-usb_modeswitch.rules
```

```
# Realtek 8211CU Wifi AC USB
ATTR{idVendor}=="0bda", ATTR{idProduct}=="1a2b", RUN+="usb_modeswitch -K -v 0bda -p 1a2b"

LABEL="modeswitch_rules_end"
```
