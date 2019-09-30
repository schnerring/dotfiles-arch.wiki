For the layout of the partition table, naturally the [GUID Partition Table (GPT)][Wikipedia - GUID Partition Table] standard is used since it's part of the UEFI standard.

## Partitioning Layout

    NAME        SIZE    LINUX MNT POINT        WIN MNT POINT   TYPE
    nvme0n1     953G
    ├─nvme0n1p1 500M    /boot/efi                              EF00 (EFI System)
    ├─nvme0n1p2  16M                                           0C01 (Microsoft reserved)
    ├─nvme0n1p3 100G    /mnt/windows/system    C: (System)     0700 (Microsoft basic data)
    ├─nvme0n1p4  50G    /mnt/windows/data      D: (Data)       0700 (Microsoft basic data)
    ├─nvme0n1p5 150G    /mnt/windows/games     E: (Games)      0700 (Microsoft basic data)
    ├─nvme0n1p6 200G                                           8E00 (Linux LVM)
    └─nvme0n1p7 500M    /boot                                  8300 (Linux filesystem)

- `Windows Bootloader` and `GRUB` reside on the `EFI partition`
- Windows partitions:
  - `Microsoft reserved (MSR)`: required by Windows
  - `C: (System) / "Windows root"`: common programs, drivers etc. __*__
  - `D: (Data) / "Windows home"`: user downloads, documents, pictures etc. __**__
  - `E: (Games) / Steam library`: savegames etc. __**__
- Linux partitions
  - `LUKS` encrypted `dm-crypt` volume with encrypted `LVM` partitions inside
  - `/boot` partition(s): unencrypted

__*__ data doesn't persist throughout OS reinstalls
__**__ data persists throughout OS reinstalls

Around 2.5 GiB are left unused at the end of the drive. This allows adding `/boot` partitions for extra Linux installations.

If I *really* cared about utilizing that space, I could use it for overprovisioning in the meantime. But even if I'd perform 24/7 torture write testing benchmarks - a very atypical workload even for powerusers - I highly doubt I'd see any performance gains.

## LVM on LUKS

### Layout

To encrypt `nvme0n1p6`, `dm-crypt` and its `LUKS` subsystem is used. Inside the encrypted partition the `LVM` container is setup.

    NAME                                TYPE    SIZE    MOUNTPOINT
    nvme0n1p6                           part
    └─cryptlvm                          crypt                
      ├─schnerring--desktop-arch--swap  lvm      38G     [SWAP]
      ├─schnerring--desktop-arch--root  lvm      32G     /
      ├─schnerring--desktop-arch--var   lvm      30G     /var
      └─schnerring--desktop-arch--home  lvm     113G     /home

- `cryptlvm`: `LUKS` encrypted, LVM `Physical Volume (PV)`
- `schnerring-desktop`: LVM `Volume Group (VG)`
- `arch-swap`, `arch-root`, `arch-var`, `arch-home`: the LVM `Logical Volumes (LV)`

## Partition alignment

Partition alignment needs to happen on every layer of the storage system, to increase performance, SSD longevity etc.

> `fdisk`, `gdisk` and `parted` handle alignment automatically. See [GNU Parted#Check alignment](https://wiki.archlinux.org/index.php/GNU_Parted#Check_alignment) if you want to verify your alignment after partitioning. [source][Arch Wiki - Partitioning#Partition_alignment]

The same holds true for `cryptsetup` and LVM tools like `pvcreate`, `vgcreate` and `lvcreate`.

Nowadays, I monstly stick with default settings. If you want to read more about my reasoning behind that, check out the wiki article about [partition alignment](Partition-Alignment).

## Links

- [Wikipedia - GUID Partition Table]
- [Arch Wiki - Partitioning#Partition_alignment]
- [Arch Wiki - dm-crypt - Drive Preparation]
- [Red Hat - Appendix D. LVM Volume Group Metadata]
- [man7.org - cryptsetup]

[Wikipedia - GUID Partition Table]: https://en.wikipedia.org/wiki/GUID_Partition_Table
[Arch Wiki - Partitioning#Partition_alignment]: https://wiki.archlinux.org/index.php/Partitioning#Partition_alignment
[Arch Wiki - dm-crypt - Drive Preparation]: https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation
