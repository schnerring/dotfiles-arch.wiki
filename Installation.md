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
