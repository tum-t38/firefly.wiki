Steps to replace failed HDDs

### ZFS on pig

Identify failed disk

```plaintext
zpool status
```

Find guid

```plaintext
zdb
```

Set disk to offline:

```plaintext
sudo zpool offline z06 9339617940146627062
```

Replace failed disk with new disk. Device path can usually be found in `/var/log/syslog` once the new disk is installed the OS detects it. It will be something like `/dev/sda`. However we can't use this name because it may not be persistent across reconfiguration of a pool. We need to use a unique name. To find it:

```plaintext
ls -l /dev/disk/by-id/ | grep /sda
lrwxrwxrwx 1 root root  9 Nov 14 10:36 /dev/disk/by-id/wwn-0x5000c500b57ca2b3 -> ../../sda
```

Take the name beginning with `wwn-`

```plaintext
sudo zpool replace z06 9339617940146627062  /dev/disk/by-id/wwn-...
```

### ZFS on cow

Cow is using a RAID controller that doesn't properly suppose JBOD.

Identify failed disk

```plaintext
zpool status | sudo bash megaraid-to-device
```

Find guid

```plaintext
zdb
```

Set disk to offline:

```plaintext
sudo zpool offline z06 9339617940146627062
```

Replace failed disk with new disk. Device path can usually be found in /var/log/syslog once the new disk is installed the OS detects it.

```plaintext
sudo zpool replace z06 9339617940146627062  /dev/disk/by-id/wwn-...
```

If the new disk is in a hardware raid you, need to set it to RAID0 so it will act like it's in a JBOD

```plaintext
sudo storcli64 -CfgEachDskRaid0 WB RA Direct CachedBadBBU -a0
```

This may fail at first if the drive has the  “foreign flag” set. To clear it:

```plaintext
sudo storcli64 /c0 /eall /sall show
sudo storcli64 -CfgForeign -Clear -aALL
sudo storcli64 /c0 /eall /sall show
```

MegaRAID