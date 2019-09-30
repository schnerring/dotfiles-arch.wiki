The instructions in this wiki are somewhat coupled to my desktop workstation's hardware, since that's the machine I most often tinker with. I strive to keep instructions as generic as possible, so adapting the steps to similar environments is trivial.

Windows and Arch Linux partitions are setup side by side on a *single disk*.

## UEFI

The platform's firmware implements UEFI, so in this wiki nothing related to legacy hardware and features is covered.

## 32 GB RAM

I consider playing around with [hibernation][Arch Wiki - Power Management - Suspend and hibernate] at some point. It would be pretty neat not having to worry about properly shutting down all VMs and Docker containers everytime I decide to power off the system or play some League of Legends on Windows.

This means a reasonable amount of space should be reserved for a `swap` partition. Many opinions exist in regards to the size of such a swap partition. For 32 GB RAM [Ubuntu's Swap FAQ][Ubuntu SwapFaq - How much swap do I need?] recommends a swap size of 38 GB with hibernation which sounds reasonable enough for me. In case I change my mind, resizing with LVM is simple.

## [Samsung SSD 960 PRO NVMe M.2 1TB]

Linux uses the `nvme` driver for NVMe drives, thus the main drive is addressed as [`/dev/nvme0n1` instead of `/dev/sda`][Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?] throughout the wiki.

## Nvidia GeForce GTX 1080 Ti

Generally, the open source `nouveau` driver worked fine for me. For this card though, I've had problems using power saving features. More specifically, when my monitors went to standby, it was impossible to wake them up after. These problems don't occur when using the proprietary `nvidia` drivers.

## Links

- [Arch Wiki - Power Management - Suspend and hibernate]
- [Ubuntu SwapFaq - How much swap do I need?]
- [Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]
- [Samsung SSD 960 PRO NVMe M.2 1TB]

[Arch Wiki - Power Management - Suspend and hibernate]: https://wiki.archlinux.org/index.php/Power_management/Suspend_and_hibernate
[Ubuntu SwapFaq - How much swap do I need?]: https://help.ubuntu.com/community/SwapFaq#How_much_swap_do_I_need.3F
[Why does Linux list NVMe drives as /dev/nvme0 instead of /dev/sda?]: https://superuser.com/questions/1449499/why-does-linux-list-nvme-drives-as-dev-nvme0-instead-of-dev-sda
[Samsung SSD 960 PRO NVMe M.2 1TB]: https://www.samsung.com/us/computing/memory-storage/solid-state-drives/ssd-960-pro-m-2-1tb-mz-v6p1t0bw/
