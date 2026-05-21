# Buildroot RPi Zero W - Wifi and ssh

This repo contains a minimal config to build a linux image with Buildroot that connects to Wifi and starts ssh at boot.
This should work with other Raspberrypi models.

This repo also contains a gitlab CI job to build the image (you must create a vault called ROOT_PASSWORD with root password for the pi).

## Buildroot version
buildroot-2025.02.13

## Apply your configuration

First, write down your Wifi SSID and password in the file `board/raspberrypi0w/rootfs_overlay/etc/wpa_supplicant/wpa_supplicant.conf`.

## Required packages

To build the image, you will need on ubuntu-like distros:
```
build-essential wget cpio unzip rsync bc bzip2 file perl python3 git libncurses-dev
```

## Build image

Here are the steps to follow to compile the image:

### Download Buildroot
```bash
wget https://buildroot.org/downloads/buildroot-2025.02.13.tar.gz
tar xzf buildroot-2025.02.13.tar.gz
```

### Apply configuration
```bash
rm -r buildroot-2025.02.13/board/raspberrypi0w
cp -r board/* buildroot-2025.02.13/board/
chmod +x buildroot-2025.02.13/board/raspberrypi0w/rootfs_overlay/etc/init.d/*
cd buildroot-2025.02.13
```

### Compile
```bash
make raspberrypi0w_defconfig
```

Don't forget to change the value of `BR2_TARGET_GENERIC_ROOT_PASSWD` variable for root password.

```bash
cat >> .config << 'EOF'

# WiFi - WPA Supplicant
BR2_PACKAGE_WPA_SUPPLICANT=y
BR2_PACKAGE_WPA_SUPPLICANT_NL80211=y
BR2_PACKAGE_WPA_SUPPLICANT_WEXT=y
BR2_PACKAGE_WPA_SUPPLICANT_PASSPHRASE=y

# Firmware WiFi BCM43438
BR2_PACKAGE_BRCMFMAC_SDIO_FIRMWARE_RPI=y
BR2_PACKAGE_BRCMFMAC_SDIO_FIRMWARE_RPI_WIFI=y

# SSH
BR2_PACKAGE_OPENSSH=y
BR2_PACKAGE_OPENSSH_SERVER=y
BR2_PACKAGE_OPENSSH_KEY_UTILS=y

# ifupdown pour /etc/network/interfaces
BR2_PACKAGE_IFUPDOWN_SCRIPTS=y
BR2_ROOTFS_OVERLAY="board/raspberrypi0w/rootfs_overlay"

BR2_TARGET_GENERIC_ROOT_PASSWD="password"
EOF
```

```bash
make olddefconfig
make -j$(nproc)
```

### Flash the image on sd card

You can use any soft to burn the image on sd card but with dd:
```bash
sudo dd if=output/images/sdcard.img of=/dev/mmcblk0 bs=4M conv=fsync status=progress
```
