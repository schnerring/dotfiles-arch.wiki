## Header 1

It's a known fact that SSDs life time is limited.

Various sources recommend partition alignment the Erase Block Size (EBS) of the drive. This has to happen on each layer of the storage system, i.e. GPT partitions, LUKS and LVM.

This has mainly been a concern in the early days of SSDs. Controllers of modern SSDs are really smart and optimized. Also, common tools used for storage alignment, i.e. `gdisk`, `cryptsetup` and `pvcreate` / `vgcreate`, have been optimized and use sane default settings to work with mainstream hardware.

If you don't care about the exact size of allocatable space of your LVM container, this doesn't matter. Where it starts mattering is if you use a TLC SSD. It's generally good practice to align partitions to your SSD's Erase Block Size to increase longevity and performance(?). TLC drives have an odd EBS of 1.5 MiB. That's not a power of 2 and none of the partitioning tooling I know of takes this into account.

## Links

- [Arch Wiki - Partitioning#Partition_alignment]
- [Arch Wiki - LVM#Create_physical_volumes]

- [superuser - Is alignment to erase block size needed for modern SSD's?]
- [Server Fault - SSD, Erase Block Size & LVM: PV on raw device, Alignment]

- [Gentoo Wiki - SSD#Formatting]
- [Gentoo Wiki - SSD#Configuring_for_erase_block_size]

- [Ted's Homepage - Aligning filesystems to an SSD’s erase block size]
- [The Last Monkey - Magic soup: ext4 with SSD, stripes and strides.]
- [Infernix - LVM, TLC NAND and the power of 2 problem]
- [Manjaro Forums - SSD: Samsung 960 Evo - Alignment and erase block size]

[Arch Wiki - Partitioning#Partition_alignment]: https://wiki.archlinux.org/index.php/Partitioning#Partition_alignment
[Arch Wiki - LVM#Create_physical_volumes]: https://wiki.archlinux.org/index.php/LVM#Create_physical_volumes

[superuser - Is alignment to erase block size needed for modern SSD's?]: https://superuser.com/questions/492084/is-alignment-to-erase-block-size-needed-for-modern-ssds
[Server Fault - SSD, Erase Block Size & LVM: PV on raw device, Alignment]: https://serverfault.com/questions/356534/ssd-erase-block-size-lvm-pv-on-raw-device-alignment


[Gentoo Wiki - SSD#Formatting]: https://wiki.gentoo.org/wiki/SSD#Formatting
[Gentoo Wiki - SSD#Configuring_for_erase_block_size]: https://wiki.gentoo.org/wiki/

[Ted's Homepage - Aligning filesystems to an SSD’s erase block size]: https://tytso.livejournal.com/2009/02/20/SSD#Configuring_for_erase_block_size
[The Last Monkey - Magic soup: ext4 with SSD, stripes and strides.]: https://thelastmaimou.wordpress.com/2013/05/04/magic-soup-ext4-with-ssd-stripes-and-strides/
[Infernix - LVM, TLC NAND and the power of 2 problem]: https://infernix.net/lvm-tlc-nand-and-the-power-of-2-problem/
[Manjaro Forums - SSD: Samsung 960 Evo - Alignment and erase block size]: https://forum.manjaro.org/t/ssd-samsung-960-evo-alignment-and-erase-block-size/20702
