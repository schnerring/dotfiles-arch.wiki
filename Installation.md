# 

This article details how to setup dual boot with Windows and Arch Linux.

Moreover, LVM on LUKS is configured, so all Linux partitions except `/boot` will be encrypted. Windows partitions will be unencrypted, to be able to conveniently mount them inside the Linux environment.

It's a reasonably secure setup for a stationary workstation at home and doesn't require much effort.

I might consider more sophisticated and secure setups like encrypting `/boot` or utilizing `secure boot` in the future, e.g. for devices that I frequently travel with.

## Preface

The instructions in this article are somewhat coupled to my desktop workstation's hardware, since that's the machine I most often tinker with. I strive to keep instructions as generic as possible, so adapting the steps to similar environments is trivial.

Windows and Arch Linux partitions are setup side by side on a *single disk*.

### Hardware specifics

#### UEFI

The platform's firmware implements UEFI, so in this article nothing related to legacy hardware and features is covered.

#### 32 GB RAM

I'm considering playing around with *hibernation* at some point, since it would be pretty neat not having to worry about properly shutting down all VMs and Docker containers, everytime I decide to power off the system or play some League of Legends on Windows.

This means a reasonable amount of space should be reserved for a `swap` partition. Many opinions exist in regards to the size of such a swap partition. For 32 GB RAM [Ubuntu's Swap FAQ](https://help.ubuntu.com/community/SwapFaq#How_much_swap_do_I_need.3F) recommends a swap size of 38 GB with hibernation which sounds reasonable enough for me. In case I change my mind, resizing with LVM is simple.

#### [Samsung SSD 960 PRO NVMe M.2 1TB](https://www.samsung.com/us/computing/memory-storage/solid-state-drives/ssd-960-pro-m-2-1tb-mz-v6p1t0bw/)

Linux uses the `nvme` driver for NVMe drives, thus the disk is addressed as [`/dev/nvme0n1` instead of `/dev/sda`][Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?] throughout the article.

#### Nvidia GeForce GTX 1080 Ti

Generally, the open source `nouveau` driver worked fine for me. For this card though, I've had problems using power saving features. More specifically, when my monitors went to standby, it was impossible to wake them up after. These problems don't occur when using the proprietary `nvidia` drivers.

## Partitioning

For the layout of the partition table, naturally the [GUID Partition Table (GPT)][Wikipedia - GUID Partition Table] standard is used since it's part of the UEFI standard.

### Partition Layout

The following is my preferred layout.

    NAME            SIZE    LINUX MNT POINT         WIN MNT POINT   TYPE
    nvme0n1         953G
    ├─nvme0n1p1     500M    /boot/efi                               EF00 (EFI System)
    ├─nvme0n1p2      16M                                            0C01 (Microsoft reserved)
    ├─nvme0n1p3     100G    /mnt/windows/system     C: (System)     0700 (Microsoft basic data)
    ├─nvme0n1p4      50G    /mnt/windows/data       D: (Data)       0700 (Microsoft basic data)
    ├─nvme0n1p5     150G    /mnt/windows/games      E: (Games)      0700 (Microsoft basic data)
    ├─nvme0n1p6     200G                                            8E00 (Linux LVM)
    └─nvme0n1p7     500M    /boot                                   8300 (Linux filesystem)

- `Windows Bootloader` and `GRUB` reside on the **EFI partition**
- Windows partitions:
  - *Microsoft reserved (MSR)*: required by Windows
  - *C: (System) / "Windows root"*: common programs, drivers etc.__*__
  - *D: (Data) / "Windows home"*: user downloads, documents, pictures etc.__**__
  - *E: (Games) / Steam library*: savegames etc.__**__
- Linux partitions
  - *`LUKS` encrypted `dm-crypt` volume*: encrypted `LVM` partitions
  - *`/boot` partition(s)*: unencrypted

__*__ data doesn't persist throughout OS reinstalls

__**__ data persists throughout OS reinstalls

Around 2.5 GiB are left unused at the end of the drive. This allows adding `/boot` partitions for extra Linux installations.

If I *really* cared about utilizing that space, I could use it for overprovisioning in the meantime. But even if I'd perform 24/7 torture write testing benchmarks - a very atypical workload even for powerusers - I highly doubt I'd see any performance gains.

### LVM on LUKS

#### Layout

To encrypt `nvme0n1p6`, `dm-crypt` and its `LUKS` subsystem will be used. Inside the encrypted partition, an `LVM` container will be setup

    NAME                                TYPE    SIZE    MOUNTPOINT
    nvme0n1p6                           part
    └─cryptlvm                          crypt                
      ├─schnerring--desktop-arch--swap  lvm      38G     [SWAP]
      ├─schnerring--desktop-arch--root  lvm      32G     /
      ├─schnerring--desktop-arch--var   lvm      30G     /var
      └─schnerring--desktop-arch--home  lvm     113G     /home

#### Metadata

When setting up `LUKS` encrypted `dm-crypt` volumes, part of the volume is reserved for metadata.

> For 512 bit key length (e.g. for aes-xts-plain with 512 bit key) the header is *2 MiB*. LUKS2 header is *4 MiB* or if created with cryptsetup < 2.1 or *16 MiB* if created with cryptsetup ≥ 2.1.
> [source: Arch Wiki][Arch Wiki - dm-crypt - Drive Preparation]

`LVM`'s *physical volumes* and *volume groups* and also store metadata:

> By default, an identical copy of the metadata is maintained in every metadata area in every physical volume within the volume group.
> [source: Red Hat LVM Documentation][Red Hat - Appendix D. LVM Volume Group Metadata]

#### Achieving *exactly* 100 GiB of usable LVM space

So, when setting up LVM on LUKS and you want the allocatable space to be e.g. *exactly* e.g 100 GiB, for "OCD reasons", metadata has to be taken into account.

The overall partition size should therefore be the following: `100 GiB + (overall metadata size)`

The overall metadata size depends on a couple of factors:

- `cryptsetup` version
- encryption type (`LUKS1`, `LUKS2` etc.)
- `--dataalignment` of LVM *Physical Volume*
- the *Physical Extent* size of LVM *Volume Group*

When using the latest version of `cryptsetup`, the metadata size of a `LUKS2` volume is **16 MiB**.

For a Physical Volume with a `--dataalignment` of 1 MiB and a Volume Group with a default Physical Extent Size of 4 MiB, overall *4 MiB* are reserved for metadata.

So the overall metadata size is **20 MiB**, meaning that the partition should be `100 GiB + 20 MiB = 102420 MiB`.

If you don't care about the exact size of allocatable space of your LVM container, this doesn't matter. Where it starts mattering is if you use a TLC SSD. It's generally good practice to align partitions to your SSD's Erase Block Size to increase longevity and performance(?). TLC drives have an odd EBS of 1.5 MiB. That's not a power of 2 and none of the partitioning tooling I know of takes this into account.

You have to provide `gdisk`, `cryptsetup`, `pvcreate` and `vgcreate` with additional arguments to properly align everything.

#### Preparing the disk

#### Partitioning with gdisk

#### Partitioning Windows partitions with diskpart

#### Windows quirks

- Set UTC, disable Internet time
- Disable Fast Boot

#### Partition alignment

[`fdisk`, `gdisk` and `parted` handle alignment automatically][Arch Wiki - Partition Alignment], so one should not have to worry about how to properly align partitions.

Even though it's an expensive product, it's not enterprise hardware, so hardware specifications from Samsung are incomplete and searching for more facts over the internet resulted in inconclusive answers.

## Links

- [Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]
- [Arch Wiki - Partition Alignment]
- [Wikipedia - GUID Partition Table]

[Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]: https://superuser.com/questions/1449499/why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda
[Arch Wiki - Partition Alignment]: https://wiki.archlinux.org/index.php/Partitioning#Partition_alignment
[Wikipedia - GUID Partition Table]: https://en.wikipedia.org/wiki/GUID_Partition_Table
[man7.org - cryptsetup]: http://man7.org/linux/man-pages/man8/cryptsetup.8.html
[Arch Wiki - dm-crypt - Drive Preparation]: https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation
[Red Hat - Appendix D. LVM Volume Group Metadata]: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/logical_volume_manager_administration/lvm_metadata
