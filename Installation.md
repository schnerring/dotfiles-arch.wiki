This article details how to setup dual boot with Windows and Arch Linux.

Moreover, LVM on LUKS is configured, so all Linux partitions except `/boot` will be encrypted. Windows partitions will be unencrypted, to be able to conveniently mount them inside the Linux environment.

It's a reasonably secure setup for a stationary workstation at home and doesn't require much effort.

I might consider more sophisticated and secure setups like encrypting `/boot` or utilizing `secure boot` in the future, e.g. for devices that I frequently travel with.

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

To encrypt `nvme0n1p6`, `dm-crypt` and its `LUKS` subsystem is used. Inside the encrypted partition the `LVM` container is setup.

    NAME                                TYPE    SIZE    MOUNTPOINT
    nvme0n1p6                           part
    └─cryptlvm                          crypt                
      ├─schnerring--desktop-arch--swap  lvm      38G     [SWAP]
      ├─schnerring--desktop-arch--root  lvm      32G     /
      ├─schnerring--desktop-arch--var   lvm      30G     /var
      └─schnerring--desktop-arch--home  lvm     113G     /home

#### Metadata

When setting up `LUKS` encrypted `dm-crypt` volumes, part of the volume is reserved for metadata.

> For 512 bit key length (e.g. for aes-xts-plain with 512 bit key) the header is **2 MiB**. LUKS2 header is **4 MiB** or if created with cryptsetup < 2.1 or **16 MiB** if created with cryptsetup ≥ 2.1.
>
> [source: Arch Wiki][Arch Wiki - dm-crypt - Drive Preparation]

`LVM`'s *physical volumes* and *volume groups* also store metadata:

> By default, an identical copy of the metadata is maintained in every metadata area in every physical volume within the volume group.
>
> [source: Red Hat LVM Documentation][Red Hat - Appendix D. LVM Volume Group Metadata]

#### Creating *exact* LVM containers

Let's say for reasons I want the usable space inside my LVM on LUKS container to be *exactly 100 GiB*.

LUKS and LVM metadata has to be taken into account, so the overall partition size is `100 GiB + (LUKS metadata size) + (LVM metadata size)`

The size of the metadata depends on a couple of factors:

- `cryptsetup` version
- encryption type: `LUKS1`, `LUKS2` etc.
- `--dataalignment` of LVM *Physical Volume* (PV)
- *Physical Extent* size of LVM *Volume Group* (VG)

When using the latest version of `cryptsetup`, the default metadata size of a `LUKS2` volume is **16 MiB**.

For a Physical Volume with a `--dataalignment` of 1 MiB and a Volume Group with a default Physical Extent Size of 4 MiB, overall *4 MiB* are reserved for metadata.

This amounts to an overall metadata size of **20 MiB**, resulting in a partition size of `100 GiB + 20 MiB = 102420 MiB`.

All of the above doesn't matter, unless you have reasons like I do or if you're using a **Triple Layer Cell (TLC)** SSD.

### Triple Layer Cell SSD

Read more about why and how to properly align partitions for TLC SSDs.

#### Preparing the disk



#### Partitioning with gdisk

#### Partitioning Windows partitions with diskpart

#### Windows quirks

- Set UTC, disable Internet time
- Disable Fast Boot

## Links

- [Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]
- [Wikipedia - GUID Partition Table]

[Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]: https://superuser.com/questions/1449499/why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda
[Wikipedia - GUID Partition Table]: https://en.wikipedia.org/wiki/GUID_Partition_Table
[man7.org - cryptsetup]: http://man7.org/linux/man-pages/man8/cryptsetup.8.html
[Arch Wiki - dm-crypt - Drive Preparation]: https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation
[Red Hat - Appendix D. LVM Volume Group Metadata]: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/logical_volume_manager_administration/lvm_metadata
