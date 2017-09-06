Microphone configuration details
===========================

Respeaker
---------
In general, the operating system requires root privileges to manipulate the hardware. The installation of respeaker microphone requires `libusb` which allows the user to fully manipulate USB devices.

In order to add the permissions, 

1. Add the following line to `/lib/udev/rules.d/50-rspk.rules`
```bash 
ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="171b", ATTRS{idProduct}=="2001", MODE="660", GROUP="plugdev"
```

2. Add the user names to the plugdev group
`sudo adduser pi plugdev`

3. Force the udev system to see the changes
```bash
sudo udevadm control --reload
sudo udevadm trigger
```

4. Unplug and replug the respeaker microphone array

5. Reboot the device
```bash
sudo init 6
```