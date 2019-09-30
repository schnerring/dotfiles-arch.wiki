Partition alignment should always be considered in regards to performance, longevity and resilience when setting up any kind of storage system. On a small scale, misaligned storage systems might even go unnoticed but when setting up more advanced storage systems on enterprise scale, e.g. RAID or ZFS, adjusting alignment and other parts of the storage system becomes more and more important.

## Preface

Throughout the article the word **alignment** refers to any alignable layer of a given storage system. E.g. a drive containing a GPT partition containing a cryptographic LUKS volume containing logical LVM partitions. The following layers are subject to alignment:

- GPT partitioning
- cryptographic LUKS volume
- LVM container

## Humble beginnings

In the early days, SSD controllers were kind of simple. Also, the whole storage ecosystem was still maladjusted to non-SSD storage. To get maximum lifetime and performance out of an SSD, lots of fiddling around was required.

We've come a long way since then. The whole ecosystem around storage evolved, as did SSD technology. And there's no stop in sight, the industry constantly keeps innovating.

Modern SSD controllers are very, very sophisticated pieces of hardware. Under the hood, many things do happen. [Garbage collection][Wikipedia - Garbage collection], [wear leveling][Wikipedia - Wear leveling], [write amplification][Wikipedia - Write amplification] to name *a few*.

While it was possible (and required) to understand everything going on under the hood to a certain degree in the early days, in my opinion it's almost impossible today.

But unless you're an electcrical engineer working for a flash memory manufacturer or someone who creates massive, enterprise-scale storage solutions, you really don't have to know about these implementation details, i.e. SSD internal specifics.

As an average consumer you should regard implementation details as black magic and trust the engineers that build SSDs and the ecosystem around it to choose *sane defaults settings* for you.

## Aligning partitioning to SSD's *Erase Block Size*

A common opinion on partition alignment is that partitions should be aligned to the Erase Block Size (EBS) of an SSD. An SSD *block* or *Erase block* is the smallest unit that can be erased by the SSD.

Generally speaking, aligning every layer of the storage system to the [Erase Block Size (EBS)]() of the SSD is a good thing thing to do.

Various sources recommend partition alignment the Erase Block Size (EBS) of the drive. This has to happen on each layer of the storage system, i.e. GPT partitions, LUKS and LVM.

This has mainly been a concern in the early days of SSDs. Controllers of modern SSDs are really smart and optimized. Also, common tools used for storage alignment, i.e. `gdisk`, `cryptsetup` and `pvcreate` / `vgcreate`, have been optimized and use sane default settings to work with mainstream hardware.

If you don't care about the exact size of allocatable space of your LVM container, this doesn't matter. Where it starts mattering is if you use a TLC SSD. It's generally good practice to align partitions to your SSD's Erase Block Size to increase longevity and performance(?). TLC drives have an odd EBS of 1.5 MiB. That's not a power of 2 and none of the partitioning tooling I know of takes this into account.

## About LUKS and LVM Metadata

When setting up LUKS encrypted volumes, part of the volume is reserved for metadata.

> For 512 bit key length (e.g. for aes-xts-plain with 512 bit key) the header is **2 MiB**. LUKS2 header is **4 MiB** or if created with cryptsetup < 2.1 or **16 MiB** if created with cryptsetup ≥ 2.1. [source][Arch Wiki - dm-crypt - Drive Preparation]

`LVM`'s *physical volumes* and *volume groups* also store metadata:

> By default, an identical copy of the metadata is maintained in every metadata area in every physical volume within the volume group. [source][Red Hat - Appendix D. LVM Volume Group Metadata]

### Creating *exact* LVM containers

Let's say for reasons I want the usable space inside my LVM on LUKS container to be *exactly 100 GiB*.

LUKS and LVM metadata has to be taken into account, so the overall partition size is `100 GiB + (LUKS metadata size) + (LVM metadata size)`

The size of the metadata depends on a couple of factors:

- `cryptsetup` version
- encryption type: `LUKS1`, `LUKS2` etc.
- `--dataalignment` of LVM *Physical Volume*
- *Physical Extent* size of LVM *Volume Group*

When using the latest version of `cryptsetup`, the default metadata size of a `LUKS2` volume is **16 MiB**.

For a Physical Volume with a `--dataalignment` of 1 MiB and a Volume Group with a default Physical Extent Size of 4 MiB, overall *4 MiB* are reserved for metadata.

This amounts to an overall metadata size of **20 MiB**, resulting in a partition size of `100 GiB + 20 MiB = 102420 MiB`.

All of the above doesn't matter, unless you have reasons like I do or if you're using a **Triple Layer Cell (TLC)** SSD.

## Triple Layer Cell SSD

Read more about why and how to properly align partitions for TLC SSDs.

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

[Red Hat - Appendix D. LVM Volume Group Metadata]: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/logical_volume_manager_administration/lvm_metadata
[man7.org - cryptsetup]: http://man7.org/linux/man-pages/man8/cryptsetup.8.html

[Wikipedia - Wear leveling]: https://en.wikipedia.org/wiki/Wear_leveling
[Wikipedia - Garbage collection]: https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)
[Wikipedia - Write amplification]: https://en.wikipedia.org/wiki/Write_amplification#Factors_affecting_the_value
