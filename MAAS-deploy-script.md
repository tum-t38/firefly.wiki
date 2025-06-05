sudo apt-get install csh htop bison libssl-dev libacl1-dev sqlite sqlite3 libsqlite3-dev pkg-config liburcu-dev autotools-dev automake libtool libxml2-dev attr nfs-common rpcbind nis xorg build-essential lmod hwloc libgmp-dev libmpc-dev zip m4 zip libgmp-dev libmpc-dev flex zlib1g-dev libbz2-dev ntp csh bc nethogs sysstat p7zip-full sysstat libc6-dev libtachyon-mt-0 libtachyon-mt-0-dev libnetcdf-dev freeglut3-dev libglew-dev libfreetype-dev glew-utils libssl-dev texinfo tk-dev mesa-utils libssh2-1-dev libncurses-dev

sudo tee -a /etc/fstab <<EOF
dragon:/home    /work           nfs defaults      0 0
hen:/apps       /apps           nfs defaults      0 0
pig:/zfs/s01    /zfs/s01        nfs defaults      0 0
EOF

sudo mount -a