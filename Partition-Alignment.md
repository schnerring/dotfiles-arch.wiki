Partition alignment always needs to be considered in regards to performance, longevity and resilience when setting up any kind of storage system. On a small scale, misaligned storage systems might even go unnoticed but when setting up more advanced storage systems on enterprise scale, e.g. RAID or ZFS, adjusting alignment and other parts of the storage system becomes more and more important.

## Preface

Throughout the article the word **alignment** refers to any alignable layer of a given storage system.

E.g. a drive containing a GPT partition containing a cryptographic LUKS volume containing logical LVM partitions. In this example, the following layers are subject to alignment:

- GPT partitioning
- cryptographic LUKS volume
- LVM container

## Humble beginnings

First generation SSD's controllers were kind of simple. On top of that, the whole storage ecosystem was still maladjusted to non-SSD storage. To get maximum lifetime and performance out of first generation SSDs, lots of fiddling around was required. That's how it usually is with new technology.

But we've come a long way since then. The whole ecosystem around storage evolved, as did SSD technology. And there's no stop in sight, the industry constantly keeps innovating.

Modern SSD controllers are very, very sophisticated pieces of hardware. Under the hood, many things happen. [Garbage collection][Wikipedia - Garbage collection], [wear leveling][Wikipedia - Wear leveling], [write amplification][Wikipedia - Write amplification] to name *a few*.

While it was possible (and required) to understand everything going on under the hood to a certain degree in the early days, in my opinion it's almost impossible today.

So unless you're an electcrical engineer working for a flash memory manufacturer or someone who creates massive, enterprise-scale storage solutions, you really don't have to know about these implementation details, i.e. SSD internal specifics.

As an average consumer you should regard implementation details as black magic and trust the engineers that build SSDs and the ecosystem around it to choose *sane default settings* for you.

### MiB alignment

> `fdisk`, `gdisk` and `parted` handle alignment automatically. See [GNU Parted#Check alignment](https://wiki.archlinux.org/index.php/GNU_Parted#Check_alignment) if you want to verify your alignment after partitioning. [source][Arch Wiki - Partitioning#Partition_alignment]

By default, `gdisk` aligns on 2048-sector boundaries on a 512B sector drive which happens to be 1 MiB.

`cryptsetup` reserves space for metadata which by default is MiB aligned.

`pvcreate`, `vgcreate` and `lvcreate` default settings also use MiB alignment if used on a partitioned drive.
If `pvcreate`ing without partitioning the drive first, specify `--dataalignment 1m`.

## Aligning partitioning to SSD's *Erase Block Size*

It's a popular opinion that alignment to the *Erase Block Size (EBS)* of an SSD is a good idea. An SSD *block* or *Erase block* is the smallest unit that can be erased by the SSD.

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
[superuser - Is partition alignment to SSD erase block size pointless?]: https://superuser.com/questions/1243559/is-partition-alignment-to-ssd-erase-block-size-pointless
[Server Fault - SSD, Erase Block Size & LVM: PV on raw device, Alignment]: https://serverfault.com/questions/356534/ssd-erase-block-size-lvm-pv-on-raw-device-alignment
[The Lone Sysadmin - Disk Partition Alignment Is Still Important]: https://lonesysadmin.net/2013/12/09/disk-partition-alignment-still-important/
[flashdba - Understanding Flash: Blocks, Pages and Program / Erases]: https://flashdba.com/2014/06/20/understanding-flash-blocks-pages-and-program-erases/

[Gentoo Wiki - SSD#Formatting]: https://wiki.gentoo.org/wiki/SSD#Formatting
[Gentoo Wiki - SSD#Configuring_for_erase_block_size]: https://wiki.gentoo.org/wiki/

[Ted's Homepage - Aligning filesystems to an SSD’s erase block size]: https://tytso.livejournal.com/2009/02/20/SSD#Configuring_for_erase_block_size
[The Last Monkey - Magic soup: ext4 with SSD, stripes and strides.]: https://thelastmaimou.wordpress.com/2013/05/04/magic-soup-ext4-with-ssd-stripes-and-strides/
[Infernix - LVM, TLC NAND and the power of 2 problem]: https://infernix.net/lvm-tlc-nand-and-the-power-of-2-problem/
[Manjaro Forums - SSD: Samsung 960 Evo - Alignment and erase block size]: https://forum.manjaro.org/t/ssd-samsung-960-evo-alignment-and-erase-block-size/20702

[Wikipedia - Wear leveling]: https://en.wikipedia.org/wiki/Wear_leveling
[Wikipedia - Garbage collection]: https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)
[Wikipedia - Write amplification]: https://en.wikipedia.org/wiki/Write_amplification#Factors_affecting_the_value
