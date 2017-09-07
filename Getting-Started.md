In this Getting Started Guide, we will build a complete weather assistant from scratch, using the [Snips Voice Platform](https://www.snips.ai) and the [Snips Skills Manager](https://github.com/snipsco/snipsskills) for handling intents and executing skills.

The following hardware is used:

1. A Raspberry Pi 3 Model B ($39 on [Adafruit](https://www.adafruit.com/product/3055))
2. An SD card ($11 on [Amazon](https://www.amazon.com/SanDisk-MicroSDHC-Standard-Packaging-SDSDQUAN-008G-G4A/dp/B00M55C0VU/))
3. A USB microphone ($16 on [Amazon](https://www.amazon.com/Tonor-Professional-Condenser-Microphone-Computer/dp/B01142EPO4/))
4. A speaker ($26 on [Amazon](https://www.amazon.com/JBL-Portable-Wireless-Bluetooth-Strap-Hook/dp/B00TFGWAA8/))

## Setting up the Raspberry Pi

### Installing the Raspbian image

Snips is running on Raspbian, so head over to the [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/) website and download the latest image of the OS. Burn the image on the SD card, either using [Etcher](https://etcher.io/), or the command line, as explained in the [Raspberry Guide](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md).

### Setting up Wi-Fi (optional)

*If your Raspberry Pi is connected via Ethernet, you can skip this step.*

Make sure your SD card is still mounted on your computer (Etcher unmounts it automatically, so you need to remount it, for instance by pulling it out and in again).

Now head over to the `boot` folder of the SD card. For instance, on Mac, it will be located in `Volumes/boot`:

```sh
$ cd /Volumes/boot
```

In it, create two empty files: `ssh` and `wpa_supplicant`:

```sh
$ touch ssh
$ touch wpa_supplicant.conf
```

Copy the following snippet to `wpa_supplicant.conf`:

```sh
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
        ssid="<Your Wi-Fi network name>"
        psk="<Your Wi-Fi passphrase>"
}
```

replacing the `ssid` and `psk` fields with your Wi-Fi network name and passphrase.

### Installing the Snips Platform

## Configuring the Snipsfile

## Running