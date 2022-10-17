# **Bluetooth Configuration Changes**

## **Keyboard connect faster on startup**
wip

## **Earbuds no autoconnect**
wip

## **HiFi codecs when also using headset mic** 
wip

## **Bluetooth Power Reporting in Gnome Settings**
Edited bluez config with command \
``sudo systemctl edit bluetooth.service``. \
Add \
``[Service]
ExecStart=
ExecStart=/usr/libexec/bluetooth/bluetoothd --experimental`` \
to file and restart the service with \
```systemctl restart bluetooth.service``` [verify]
