# Linux and Windows interoperability

## Reading Linux filesystem

### BTRFS Support

To edit and read files on a btrfs filesystem via the windows explorer install
the [winbtrfs](https://github.com/maharmstone/btrfs) driver

### Decrypting filesystem

To decrypt LUKS encrypted filesystem on Windows you can use WSL and
`cryptsetup`. You can find more information
[here](https://gist.github.com/d4v3y0rk/e19d346ec9836b4811d4fecc1e1d5d64) but it
may not be up to date.

## Reading Windows filesystem

### Reading from BitLocker encrypted device

#### Using dislocker

Follow the README at [dislocker](https://github.com/Aorimn/dislocker/).

#### Using cryptsetup

To open:

```bash
sudo cryptsetup open --type bitlk /dev/sdb1 encrypt_shared
sudo mkdir /mnt/shared
sudo mount -t ntfs3 /dev/mapper/encrypt_shared /mnt/shared
```

To close:

```bash
sudo umount /mnt/shared
sudo cryptsetup close encrypt_shared
```

[cryptsetup man page](https://www.man7.org/linux/man-pages/man8/cryptsetup.8.html#BITLK_(WINDOWS_BITLOCKER_COMPATIBLE)_EXTENSION)

[auto mount and more](https://www.reddit.com/r/ManjaroLinux/comments/trejc3/how_to_mount_a_bitlocker_ntfs_partition_with/)

## Bluetooth

To pair devices on dual boot setups you need to change the pairing keys on your
Linux install so that they are consistent with what Windows is using. To do this
install and setup [bt-dualboot](https://github.com/x2es/bt-dualboot) on Linux.

[Read more on ArchWiki](https://wiki.archlinux.org/title/Bluetooth#Dual_boot_pairing)

## Booting directly to Windows

To set Windows as the default boot entry only for the next boot you can use
`grub-reboot`.

First of all get the number of the boot entry you want to boot into:

```bash
sudo grep -i "menuentry '" /boot/grub/grub.cfg
```

Then run the `grub-reboot` and reboot:

```bash
sudo grub-reboot 4 && reboot
```

## Secure boot

To setup secure boot on ArchLinux or any of its derivatives follow
[this page](https://wiki.cachyos.org/configuration/secure_boot_setup/).

[Read more on ArchWiki](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)

## Hibernation

When dual booting Windows and Linux remember to not mount and filesystem as
writable on both systems, because this may occur in data loss.

It is possible to hibernate both Windows and Linux at the same time using two
ESP partitions on seperate physical drives (there can only be one ESP partition
on one drive) though it's not recommended because of potential data loss.

[Read more on ArchWiki](https://wiki.archlinux.org/title/Dual_boot_with_Windows#Disable_Fast_Startup_and_enable_hibernation)

## Windows apps on Linux

- [Affinity Apps](https://github.com/Twig6943/AffinityOnLinux)
- [MS Office](https://github.com/tazihad/msoffice-bottle) (2010, 2013 and 2016
  in Bottles)
- [Adobe Photoshop](https://github.com/mhzen/bottles-photoshop) (CC 2024 in
  Bottles)
- [Winapps](https://github.com/winapps-org/winapps) - Runs Windows apps via a VM
  or a Docker container with the help of RDP.
