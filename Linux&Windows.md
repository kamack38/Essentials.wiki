# Linux and Windows interoperability

## BTRFS Support

To edit and read files on a btrfs filesystem via the windows explorer install
the [winbtrfs](https://github.com/maharmstone/btrfs) driver

## Bluetooth

To pair devices on dual boot setups you need to change the pairing keys on your
Linux install so that they are consistent with what Windows is using. To do this
install and setup [bt-dualboot](https://github.com/x2es/bt-dualboot) on Linux.

[Read more on ArchWiki](https://wiki.archlinux.org/title/Bluetooth#Dual_boot_pairing)

## Secure boot

To setup secure boot on ArchLinux or any of its derivatives follow
[this page](https://wiki.cachyos.org/configuration/secure_boot_setup/).

## Hibernation

When dual booting Windows and Linux remember to not mount and filesystem as
writable on both systems, because this may occur in data loss.

It is possible to hibernate both Windows and Linux at the same time using two
ESP partitions on seperate physical drives (there can only be one ESP partition
on one drive) though it's not recommended because of potential data loss.

[Read more on ArchWiki](https://wiki.archlinux.org/title/Dual_boot_with_Windows#Disable_Fast_Startup_and_enable_hibernation)
