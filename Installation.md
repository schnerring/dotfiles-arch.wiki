This article details how to setup dual boot with Windows and Arch Linux.

Moreover, LVM on LUKS is configured, so all Linux partitions except `/boot` will be encrypted. Windows partitions will be unencrypted, to be able to conveniently mount them inside the Linux environment.

It's a reasonably secure setup for a stationary workstation at home and doesn't require much effort.

I might consider more sophisticated and secure setups like encrypting `/boot` or utilizing `secure boot` in the future, e.g. for devices that I frequently travel with.

## Partitioning

### Preparing the disk

#### Partitioning with gdisk

#### Partitioning Windows partitions with diskpart

#### Windows quirks

- Set UTC, disable Internet time
- Disable Fast Boot

## Links

- [Wikipedia - GUID Partition Table]

[Wikipedia - GUID Partition Table]: https://en.wikipedia.org/wiki/GUID_Partition_Table
[man7.org - cryptsetup]: http://man7.org/linux/man-pages/man8/cryptsetup.8.html
[Arch Wiki - dm-crypt - Drive Preparation]: https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation
[Red Hat - Appendix D. LVM Volume Group Metadata]: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/logical_volume_manager_administration/lvm_metadata
