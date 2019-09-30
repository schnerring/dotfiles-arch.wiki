## Layout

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

## About metadata

When setting up LUKS encrypted volumes, part of the volume is reserved for metadata.

> For 512 bit key length (e.g. for aes-xts-plain with 512 bit key) the header is **2 MiB**. LUKS2 header is **4 MiB** or if created with cryptsetup < 2.1 or **16 MiB** if created with cryptsetup ≥ 2.1. [source][Arch Wiki - dm-crypt - Drive Preparation]

`LVM`'s *physical volumes* and *volume groups* also store metadata:

> By default, an identical copy of the metadata is maintained in every metadata area in every physical volume within the volume group. [source][Red Hat - Appendix D. LVM Volume Group Metadata]

### Creating *exact* LVM containers

Let's say for reasons I want the usable space for LVs to be *exactly 100 GiB*.

When creating the partition, LUKS and LVM metadata has to be taken into account:

    (partition size) = 100 GiB + (LUKS metadata size) + (LVM metadata size)

The size of the metadata depends on these factors:

- `cryptsetup` version
- encryption type: `LUKS1`, `LUKS2` etc.
- `--dataalignment` of Physical Volume
- *Physical Extent* size of VG

When using the latest version of `cryptsetup` with `--type LUKS2`, **16 MiB** are reserved for metadata.

For a Physical Volume with a `--dataalignment` of 1 MiB and a Volume Group with a default Physical Extent Size of 4 MiB, *4 MiB* are reserved for metadata.

    (partition size) = 100 GiB + 16 MiB + 4 MiB = 102420 MiB

## Links

- [Red Hat - Appendix D. LVM Volume Group Metadata]
- [man7.org - cryptsetup]

[Red Hat - Appendix D. LVM Volume Group Metadata]: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/logical_volume_manager_administration/lvm_metadata
[man7.org - cryptsetup]: http://man7.org/linux/man-pages/man8/cryptsetup.8.html
