This article details how to setup dual boot with Windows and Arch Linux on a UEFI system.

Moreover, LVM on LUKS is configured for Arch Linux, so all Linux partitions except `/boot` will be encrypted.

It's a reasonably secure setup for a stationary workstation at home and doesn't require much effort. I learned plenty about `cryptsetup`, `luks2`, `LVM` and more.

In the future, I might consider more sophisticated and secure setups like encrypting `/boot` or utilizing `secure boot`.
