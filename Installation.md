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

## Partitioning

For the layout of the partition table, naturally the [GUID Partition Table (GPT)][Wikipedia - GUID Partition Table] standard is used since it is part of the UEFI standard.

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
  - **Microsoft reserved (MSR)**: required by Windows
  - **C: (System)**: "Windows root"; containing common programs, drivers etc.__*__
  - **D: (Data)**: "Windows home"; User downloads, documents, pictures etc.__**__
  - **E: (Games)**: Steam library; savegames etc.__**__
- Linux partitions:
  - `luks2` **cryptographic volume**, containing everything except `/boot`
  - `/boot` partition(s)

__*__ data doesn't persist throughout OS reinstalls
__**__ data persists throughout OS reinstalls

Around 2.5 GiB are left unused at the end of the drive. This allows adding `/boot` partitions for extra Linux installations.

If I *really* cared about utilizing that space, I could use it for overprovisioning in the meantime. But even if I'd perform 24/7 torture write testing benchmarks - a very atypical workload even for a poweruser - I highly doubt I'd see any performance gains.

### LVM Layout

The partition `nvme0n1p6` contains the cryptographic `luks2` volume. Inside that volume an LVM

    NAME                                TYPE    SIZE    MOUNTPOINT
    nvme0n1p6                           part
    └─cryptlvm                          crypt                
      ├─schnerring--desktop-arch--swap  lvm      38G     [SWAP]
      ├─schnerring--desktop-arch--root  lvm      32G     /
      ├─schnerring--desktop-arch--var   lvm      30G     /var
      └─schnerring--desktop-arch--home  lvm     113G     /home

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
