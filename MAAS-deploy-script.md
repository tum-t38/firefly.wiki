```bash
#!/bin/bash

sudo apt-get install csh htop bison libssl-dev libacl1-dev sqlite sqlite3 libsqlite3-dev pkg-config liburcu-dev autotools-dev automake libtool libxml2-dev attr nfs-common rpcbind nis xorg build-essential lmod hwloc libgmp-dev libmpc-dev zip m4 zip libgmp-dev libmpc-dev flex zlib1g-dev libbz2-dev ntp csh bc nethogs sysstat p7zip-full sysstat libc6-dev libtachyon-mt-0 libtachyon-mt-0-dev libnetcdf-dev freeglut3-dev libglew-dev libfreetype-dev glew-utils libssl-dev texinfo tk-dev mesa-utils libssh2-1-dev libncurses-dev

sudo tee -a /etc/fstab <<EOF
dragon:/home    /work           nfs defaults      0 0
hen:/apps       /apps           nfs defaults      0 0
pig:/zfs/s01    /zfs/s01        nfs defaults      0 0
EOF

sudo mount -a

sudo echo "domain t38.ph.tum.de server nissrv" | sudo tee -a /etc/yp.conf
cd /var/yp && sudo make

sudo sed -i 's/YPBINDARGS=/YPBINDARGS=-no-dbus -broadcast /' /etc/default/nis

(cat <<EOF
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

nvidia-smi -pm 1

exit 0
EOF
      ) | sudo tee /etc/rc.local > /dev/null

sudo chmod +x /etc/rc.local

##
## fix stalling ssh login
## https://github.com/systemd/systemd/issues/7074
##
sudo sed -i 's/^IPAddressDeny/#IPAddressDeny/' /lib/systemd/system/systemd-logind.service
sudo systemctl daemon-reload
sudo systemctl restart systemd-logind


```