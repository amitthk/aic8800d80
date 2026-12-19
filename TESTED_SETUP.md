# Tested Linux & KVM/libvirt VM Setup (AIC8800D80 "Pandora 88M80")

This documents a verified end-to-end setup for the AIC8800D80 USB Wi-Fi 6
adapter (`1111:1111` Pandora International Ltd. `88M80`), including Access Point
(AP) mode and KVM/libvirt USB passthrough.

## Verified Environment

| Component | Version / Details |
|---|---|
| **Adapter** | AIC8800D80 ("Pandora 88M80" clone), `chip_id=7, chip_mcu_id=0` |
| **Driver branch** | `main` (for `chip_mcu_id=0`; use `legacy-mcu1` if `dmesg` reports `chip_mcu_id=1`) |
| **Host OS (passthrough host & build test)** | Fedora 41, kernel `6.17.10-100.fc41.x86_64`, libvirt 10.6 |
| **Guest VM OS (running AP)** | Debian 13 (trixie) `generic` amd64, kernel `6.12.122+deb13-amd64` |
| **VM sizing** | 2 vCPU, 768 MB RAM (minimum 2 vCPU — see passthrough notes below) |
| **Tested modes** | WPA2 AP mode (`iw list` confirms `* AP`), DHCP/DNS gateway, cold start & guest reboot |

## USB ID Transitions

| Stage | USB ID | Description |
|---|---|---|
| Plugged in (default) | `1111:1111` | Pandora `88M80` in USB Mass Storage (CD-ROM) mode |
| After `usb_modeswitch` | `a69c:8d80` | AICSemi `AIC Wlan` (pre-firmware) |
| After driver loads firmware | `a69c:8d81` | AICSemi `AIC 8800D80` (operational Wi-Fi + BT) |

## Step 1: Switch from CD-ROM Mode (`1111:1111` -> `a69c:8d80`)

Install `usb_modeswitch` (`apt install usb-modeswitch` on Debian/Ubuntu,
`dnf install usb_modeswitch` on Fedora), then install the config and udev rule:

```bash
sudo install -D -m 0644 usb_modeswitch/1111_1111 /etc/usb_modeswitch.d/1111:1111
sudo install -D -m 0644 aic.rules /etc/udev/rules.d/90-aic8800.rules
sudo udevadm control --reload-rules
```

The filename in `/etc/usb_modeswitch.d/` **must** use a colon (`1111:1111`).
`aic.rules` matches `ATTR{product}=="88M80*"` so it only switches this adapter
and not unrelated `1111:1111` devices.

To switch immediately without replugging:

```bash
lsusb -d 1111:1111
sudo usb_modeswitch -b <BUS> -g <DEV> -c /etc/usb_modeswitch.d/1111:1111
lsusb -d a69c:8d80
```

## Step 2: Install the Driver (DKMS)

Prerequisites:
- **Debian 13**:
  ```bash
  sudo apt-get install -y build-essential linux-headers-$(uname -r) dkms git \
    usbutils iw wireless-regdb rfkill usb-modeswitch eject
  ```
- **Fedora 41**:
  ```bash
  sudo dnf install -y kernel-devel kernel-headers gcc make dkms git usbutils iw usb_modeswitch
  ```

Run the bundled installer:

```bash
sudo ./install.sh
```

Verify:

```bash
dkms status
lsusb | grep -i a69c                                # should show a69c:8d81
sudo dmesg | grep -i chip_mcu_id                    # confirms main vs legacy-mcu1
iw dev                                              # lists wlx... interface
iw list | grep -A10 'Supported interface modes'     # confirms * AP
```

## KVM / libvirt USB Passthrough Notes

1. **Host handles mode-switch only**: install `usb_modeswitch` + the `1111:1111`
   config/udev rule on the host, and do **not** install the AIC8800 Wi-Fi driver
   on the host.
2. **Use a full guest kernel**: use Debian's `generic` image, **not**
   `genericcloud` (the cloud kernel omits `cfg80211` and USB Wi-Fi support).
   Also give the VM a video device (`--video model.type=vga`), as Debian 13's
   GRUB resets without one.
3. **Pass through both `a69c:8d80` and `a69c:8d81`** with
   `startupPolicy='optional'`, and trigger a host udev script to re-attach on
   `a69c:8d8[01]` add events. When the guest driver uploads firmware to `8d80`,
   the dongle disconnects and re-enumerates as `8d81` on a new USB device number;
   libvirt only resolves vendor:product at attach time.
4. **Keep at least 2 vCPUs** (768 MB RAM is plenty at runtime): with 1 vCPU,
   in-guest firmware upload can time out, causing the dongle to reset-loop and
   QEMU to spin at 100% CPU with host `usbfs: did not claim interface 0` errors.
