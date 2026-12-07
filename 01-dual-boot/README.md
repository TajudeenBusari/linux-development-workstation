# Dual Boot Ubuntu and Windows 11

A practical guide to installing Ubuntu alongside an existing Windows 11 installation without intentionally removing Windows or its files.

## 1. Tested environment

| Component | Specification |
|---|---|
| Computer | Lenovo laptop |
| Processor | Intel Core i5-8350, 4 cores / 8 threads |
| RAM | 32 GB |
| Storage | 1 TB SSD |
| Firmware | UEFI |
| Partition scheme | GPT |
| Existing OS | Windows 11 |
| Linux distribution | Ubuntu 26.04.1 LTS (amd64) |
| Installation medium | 64 GB USB flash drive |
| USB creation tool | Rufus |

## 2. Prepare Windows 11

- Back up important files to a separate drive or cloud storage.
- Connect the laptop to its charger.
- Check firmware mode using `msinfo32` and confirm UEFI.
- Open PowerShell or Command Prompt as Administrator and check BitLocker:

```powershell
manage-bde -status
```

In this installation, BitLocker was fully decrypted and protection was off. If encryption is enabled, save the recovery key and review the implications before changing encryption settings. Do not proceed until the disk is ready for resizing and the installer supports the configuration.

Disable hibernation and Fast Startup:

```powershell
powercfg /h off
```

Secure Boot was already disabled on the tested machine. Disabling it is not generally required for Ubuntu.

## 3. Download Ubuntu and create a bootable USB

Download the Ubuntu Desktop ISO from [Ubuntu](https://ubuntu.com/download/desktop) and [Rufus](https://rufus.ie/).

Verify the ISO checksum against the official SHA256SUMS for the exact release:

```powershell
Get-FileHash .\ubuntu-26.04.1-desktop-amd64.iso -Algorithm SHA256
```

Insert the USB drive and configure Rufus:

| Setting | Value |
|---|---|
| Device | USB flash drive (64 GB in this example) |
| Boot selection | Ubuntu Desktop ISO |
| Partition scheme | GPT |
| Target system | UEFI (non-CSM) |
| File system | Large FAT32 (Rufus default in this installation) |
| Persistence | None |

Click **Start** and wait for completion. Rufus erases the selected USB drive, so verify the device carefully.

## 4. Allocate disk space for Ubuntu

1. Press `Win + R`, enter `diskmgmt.msc`, and press Enter.
2. Right-click the Windows `C:` partition and select **Shrink Volume**.
3. Enter the desired amount to shrink. This installation used `512000` MB (approximately 500 GiB).
4. Click **Shrink**.
5. Leave the resulting space **unallocated**. Do not create or format a Windows volume there.

The tested SSD had approximately 537 GB (decimal) of unallocated space after shrinking. Do not delete the EFI, Microsoft reserved or Windows recovery partitions.

## 5. Boot from the USB drive

1. Restart the laptop with the USB connected.
2. Press `F12` during startup to open the Lenovo boot menu (other manufacturers may use a different key).
3. Select the UEFI USB device.
4. Start Ubuntu and enter the live desktop using the try/install options.

Optionally verify the partition layout from the live terminal:

```bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
sudo parted /dev/nvme0n1 print free
```

The disk name above is specific to the tested laptop. Identify your own internal disk before running the second command.

## 6. Install Ubuntu alongside Windows

1. Open the Ubuntu installer and select your language and keyboard layout.
2. Connect to the internet and apply installer updates if offered.
3. Select **Interactive installation** and the default application selection.
4. Select third-party drivers and media codecs if desired.
5. Choose **Install Ubuntu alongside Windows Boot Manager**.
6. Select the correct internal SSD and ensure Ubuntu uses the intended free space.
7. Choose encryption according to your requirements (no Ubuntu disk encryption was selected in this installation).
8. Create your user account, computer name and password, and select your time zone.
9. Review all proposed partition changes before clicking **Install**.

### Expected partition layout on the tested laptop

| Partition | Purpose | Installation action |
|---|---|---|
| `/dev/nvme0n1p1` | EFI system partition | Reuse as `/boot/efi`, without formatting |
| `/dev/nvme0n1p2` | Microsoft reserved | Preserve |
| `/dev/nvme0n1p3` | Windows 11 (NTFS) | Preserve |
| `/dev/nvme0n1p4` | Windows recovery | Preserve |
| `/dev/nvme0n1p5` | Ubuntu (ext4) | Create and format as `/` |

> **Warning:** Never select **Erase disk and install Ubuntu** when preserving Windows. If the alongside option is missing or the proposed changes would erase Windows partitions, stop and investigate before continuing.

Click **Install** only after confirming the proposed changes and your backups.

## 7. Restart and verify dual boot

When installation completes:

1. Click **Restart Now**.
2. Remove the USB when prompted and press Enter.
3. Select Ubuntu from the GRUB boot menu, if displayed, and log in.
4. Restart and select **Windows Boot Manager** to verify Windows still boots.

If GRUB does not appear, use the firmware boot menu (`F12` on the tested Lenovo) to select the desired OS. Investigate the UEFI boot order if necessary.

Useful Ubuntu verification commands:

```bash
lsb_release -a
free -h
df -h /
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
sudo efibootmgr -v
```

## 8. Update Ubuntu

Boot into Ubuntu, open the terminal (`Ctrl + Alt + T`), and run:

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

## 9. Installation outcome

- [x] Windows files backed up before installation.
- [x] Ubuntu installed successfully alongside Windows 11.
- [x] Ubuntu boot and login verified.
- [x] Windows 11 boot verified.
- [x] Ubuntu system update completed.

Both operating systems can boot independently on the same physical SSD. The final filesystem sizes and detailed EFI boot entries were not recorded in this guide.

## References

- [Ubuntu Desktop download](https://ubuntu.com/download/desktop)
- [Ubuntu installation tutorial](https://ubuntu.com/tutorials/install-ubuntu-desktop)
- [Rufus](https://rufus.ie/)

---

**Author:** Tajudeen Busari  
**Purpose:** Personal technical documentation and future reference.
