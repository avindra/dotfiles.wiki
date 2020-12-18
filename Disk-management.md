## Resiliency

If you're an openSUSE or RedHat user, you are likely using Btrfs for your root filesystem. Good job, you picked a safe, resilient and performant filesystem for your core OS.

ZFS offers most things you find in Btfrs and much more, but it has only been tested well on [illumos](https://illumos.org/). If you never heard of illumos, it is effectively the rebirth of the [SystemV](https://en.wikipedia.org/wiki/UNIX_System_V) Unix or Solaris itself. Linux support is gradually happening with [OpenZFS](https://github.com/openzfs/zfs).

## Cleanup

Any modern consumer of media from the Internet knows how easy it is to fill up devices. Be smart, don't buy a new device simply because of this problem. Software can help us. But don't fall into the trap of specialized disk cleanup programs, which have trouble keeping up with configs and locations of the myriad of software we use today.

Use [qdirstat](https://github.com/shundhammer/qdirstat), which will help you easily identify and remove unwanted files, which ensures you can use the same drives for an extended period of time (years). If you happen to be a Windows user, the equivalent program is called [windirstat](https://windirstat.net/download.html).