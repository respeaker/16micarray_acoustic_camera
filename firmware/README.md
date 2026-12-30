# reCamera Pro kernel for the 16 Mic Array

[`boot.img`](boot.img) is a boot partition image for **reCamera Pro (Rockchip RV1126B, ARM64)**. It bundles Linux **6.1.157**, the device tree and board overlays. Use it to connect the 16 Mic Array directly to the camera and capture audio through ALSA.

## What changed

- **USB role** — The camera acts as the USB **host** and the microphone array acts as the USB **device**. The `Base Board` overlay (`fdt_overlay_baseboard_1`) changes the USB OTG controller at `usb@21500000` to `dr_mode = "host"`.
- **USB audio** — The kernel includes the ALSA USB Audio driver (`snd-usb-audio`) as a built-in driver. No separate `.ko` file or `modprobe` command is needed.

## Before flashing

On the camera, check the board and kernel over SSH via Ethernet or Wi-Fi. Keep this network connection available because USB networking on the OTG port is unavailable in host mode.

```sh
tr '\0' '\n' < /proc/device-tree/model
tr '\0' '\n' < /proc/device-tree/recamera2-baseboard
uname -r
```

Expect `Rockchip RV1126B RECAMERA PRO Board` and `Base Board` for fixed host mode. If the board differs or the installed system's compatibility with this kernel is unknown, stop and check the firmware build first. Back up important data and keep the original `boot.img` from the installed firmware for recovery.

## Flash the boot partition from Linux

1. On a Linux computer, open a terminal in this repository's `firmware/` directory. Set `TOOL` to the Rockchip utility in the [reCamera Pro BSP](https://wiki.seeedstudio.com/recamera_pro_bsp_flash_boot/). Replace `/path/to/recamera-pro-sdk` with the extracted SDK directory.

   ```sh
   TOOL=/path/to/recamera-pro-sdk/tools/linux/Linux_Upgrade_Tool/upgrade_tool
   echo '8812d5c3105651ed5eedec86f07c5973f3996f98f18acb74412aaf5ebee2ba7a  boot.img' | sha256sum -c -
   ```

   Continue only if the checksum reports `boot.img: OK`.

2. Disconnect the array. Connect the camera's USB 3.0 port directly to the computer with a data cable and use stable DC power. To enter [Loader mode](https://wiki.seeedstudio.com/recamera_pro_debian/#put-recamera-pro-into-loader-mode), hold **BOOT**, briefly press **RESET**, then keep holding **BOOT** for about five seconds before releasing it.

   ```sh
   sudo "$TOOL" ld
   ```

3. Confirm that exactly one device appears with `Mode=Loader`. Write only the `boot` partition. Keep power and USB connected until the write finishes.

   ```sh
   sudo "$TOOL" di -b ./boot.img
   ```

4. After a successful write, reboot the camera and disconnect the computer's USB cable.

   ```sh
   sudo "$TOOL" rd
   ```

If the write fails, keep the camera in Loader mode and retry with the original, known-good boot image. If Linux fails to boot, re-enter Loader mode and restore that image using the same `di -b` command with its file path.

## Verify USB audio

Connect the array to the camera's USB OTG port and reconnect over SSH. Run these commands on the camera.

```sh
uname -r
tr '\0' '\n' < /proc/device-tree/usb@21500000/dr_mode
ls -d /sys/bus/usb/drivers/snd-usb-audio
cat /proc/asound/cards
cat /proc/asound/card*/stream0
```

On `Base Board`, expect kernel `6.1.157`, USB mode `host` and the driver directory. For `16 Mic Array(96K)`, check that one capture mode lists `Channels: 16`, `Format: S32_LE` and `Rates: 96000` together. Then follow the [Acoustic Camera quick start](../README.md#quick-start).
