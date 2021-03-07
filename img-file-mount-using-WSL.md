## check img info

```bash
$ fdisk -l my.img
Disk /mnt/d/Games/batocera.img: 118.7 GiB, 126773886976 bytes, 247605248 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd992ef59
Device                     Boot   Start       End   Sectors   Size Id Type
/mnt/d/Games/batocera.img1         2048   3893247   3891200   1.9G  c W95 FAT32 (LBA)
/mnt/d/Games/batocera.img2      3893248 247605247 243712000 116.2G 83 Linux
```

My target is 2nd partition, so it's start address is 1993342976 (start 3893248 * sector size 512).


## rw mount

```bash
mkdir retro
sudo mount -v -o offset=2013265920,iocharset=utf8 -t ext4 batocera.img retro
```


