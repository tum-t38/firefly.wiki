### Setup

[MagicInfo](https://displaysolutions.samsung.com/solutions/signage-solution/magicinfo) server is hosted on sheep (`10.152.219.30`) and can be reach at [info.t38.ph.tum.de:7001/MagicInfo](http://info.t38.ph.tum.de:7001/MagicInfo).

sheep is running a [VirtualBox](https://www.virtualbox.org/) VM running Windows which is reachable via MS Remote desktop at `10.152.219.30:3389`

Started with `sudo VBoxHeadless -s "Windows 10"`
Check status: `sudo vboxmanage list vms [--long]`
Restart: `sudo vboxmanage controlvm "Windows 10" reset`