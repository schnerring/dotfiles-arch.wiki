This article details how to setup dual boot with Windows and Arch Linux.

Moreover, LVM on LUKS is configured, so all Linux partitions except `/boot` will be encrypted. Windows partitions will be unencrypted, to be able to conveniently mount them inside the Linux environment.

It's a reasonably secure setup for a stationary workstation at home and doesn't require much effort.

I might consider more sophisticated and secure setups like encrypting `/boot` or utilizing `secure boot` in the future, e.g. for devices that I frequently travel with.

## Preface

The instructions in this article are somewhat coupled to my desktop workstation's hardware, since that's the machine I most often tinker with. I strive to be as generic as possible, so adapting the steps to similar environments is trivial.

### Hardware specifics

#### UEFI platform

The platform's firmware implements UEFI, so in this article nothing related to legacy hardware and features is covered.

#### 32 GB RAM

I'm considering playing around with *hibernation* at some point, since it would be pretty neat not having to worry about properly shutting down all VMs and Docker containers, everytime I decide to power off the system or play some League on Windows.

This means a reasonable amount of space should be reserved for a `swap` partition. Many opinions exist in regards to the size of such a swap partition. [Ubuntu's Swap FAQ](https://help.ubuntu.com/community/SwapFaq#How_much_swap_do_I_need.3F) recommends a swap size of 38 GB with hibernation which sounds reasonable enough for me. In case I change my mind, resizing with LVM is simple.

#### [Samsung SSD 960 PRO NVMe M.2 1TB](https://www.samsung.com/us/computing/memory-storage/solid-state-drives/ssd-960-pro-m-2-1tb-mz-v6p1t0bw/)

Linux uses the `nvme` driver for NVMe drives, thus the disk is addressed as [`/dev/nvme0n1` instead of `/dev/sda`][why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda] throughout the article.

#### Nvidia GeForce GTX 1080 Ti

#### About UEFI

Since the platform supports UEFI the partition table scheme of choice is the GUID Partition Table (GPT).

Windows and Arch Linux partitions are setup on a *single disk*. I use the , NVMe SSD in my workstation for which 

## Partitioning

GUID Partition Table (GPT) is used, since we're using a UEFI platform.

### Layout

    nvme0n1     disk    
    ├─nvme0n1p1 part    EFI Partition           500 MiB     /boot/efi
    ├─nvme0n1p2 part    Microsoft reserved       16 MiB
    ├─nvme0n1p3 part    Windows "System"    C:  100 GiB     /mnt/windows/system
    ├─nvme0n1p4 part    Windows "Data"      D:   50 GiB     /mnt/windows/data
    ├─nvme0n1p5 part    Windows "Games"     E:  150 GiB     /mnt/windows/games
    ├─nvme0n1p6 crypt   Linux LVM               XXX GiB     cryptlvm
    └─nvme0n1p5         Arch Linux boot         500 MiB     /boot

#### Preparing the disk

#### Partitioning with gdisk

#### Partitioning Windows partitions with diskpart

#### Windows quirks

- Set UTC, disable Internet time
- Disable Fast Boot

#### Partition alignment

[`fdisk`, `gdisk` and `parted` handle alignment automatically][arch-wiki:partitioning-partition_alignment], so one should not have to worry about how to properly align partitions.

Even though it's an expensive product, it's not enterprise hardware, so hardware specifications from Samsung are incomplete and searching for more facts over the internet resulted in inconclusive answers.

## Links

- [why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda]
- [Arch Wiki - Partition Alignment][arch-wiki:partitioning-partition_alignment]

[why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda]: https://superuser.com/questions/1449499/why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda
[arch-wiki:partitioning-partition_alignment]: https://wiki.archlinux.org/index.php/Partitioning#Partition_alignment
