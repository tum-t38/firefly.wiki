```
#!/bin/bash

sudo DEBIAN_FRONTEND=noninteractive apt-get -y install csh htop bison libssl-dev libacl1-dev sqlite3 libsqlite3-dev pkg-config liburcu-dev autotools-dev automake libtool libxml2-dev attr nfs-common rpcbind nis xorg build-essential lmod hwloc libgmp-dev libmpc-dev zip m4 zip libgmp-dev libmpc-dev flex zlib1g-dev libbz2-dev csh bc nethogs sysstat p7zip-full sysstat libc6-dev libtachyon-mt-0 libtachyon-mt-0-dev libnetcdf-dev freeglut3-dev libglew-dev libfreetype-dev glew-utils libssl-dev texinfo tk-dev mesa-utils libssh2-1-dev libncurses-dev munge dkms

echo "Domains=t38.ph.tum.de" | sudo tee -a /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved

sudo timedatectl set-timezone Europe/Berlin

sudo tee -a /etc/fstab <<EOF
dragon.t38.ph.tum.de:/home    /work           nfs defaults      0 0
hen.t38.ph.tum.de:/apps       /apps           nfs defaults      0 0
pig.t38.ph.tum.de:/zfs/s01    /zfs/s01        nfs defaults      0 0
EOF
sudo systemctl daemon-reload

sudo mkdir -p /apps /work /zfs/s01
sudo mount -a


(
base64 -d <<EOF 
mG7aoBht/Hmv2pjh4u+ofeSVkZO4dYZWwELPkLnY0auR7JaY3PQf308uXFEMecgBg3SB6d8IiYJ9
gO3O+pF/nFAHylCnv4aKfQut1jJ5vD0NgKMsb8eMabR5XLk3YbKyQKPiiqoQk+0P8SvBOaJWYio/
4N7J14JHUZyyrG/U0dsMv8/0xffnHmZqcE//+rMvyiihbtn+3NuuM3+APfCAIGswuVnhJaFt9TCy
9wqCRgTwh1epM9uGYBEtOkoSG8jzw3yPCDy8t5mnmoBx06jkhIPo0JPWmTnnyaKzZKZ7zcmyWVBE
FxcHSZHQ1UOfN5tHvVF1s1F8CrQq+X7cNazjFZUpBS+MWZqE64K3hlQuBTwwhPtvc6L4bv0Na1me
SoJwbMLt4TCctwBXzSdn3UVdHmzWfT25TJFwNZn/D0c8uqoVjt60XgGxumKo9tF4Qe+ESvgrKdPg
DEnU7TVjpXWWA0yVy1pRhwQlBOQ8Nb+BbVQP8IZSC/z/eglH8uCFTeB0qImSW6VDNPOMZQqDElrR
3me5T42yIsIsNbnZZ2BNIlpu6WOQ1okmQzHy6zd1m+V7RG9bn/jafojIkeIQ0AiUJmKc0K3Q2XTm
5dRRjQumrZ7oY6/42a7PaiCCnwxSEaqCwQ3imsWEcJijiAtusntC1BQMwR1gCFzuB0ff8tEL5qbk
qpzGRxaD6VYwk750OqI1OvyNdhXLEQfJllCzUbo7Hv9lACKa0xXJYSCLEsxz1gDwrfimLS2dT3er
zQ3ZoGP20PUTeSfZ0hOmZJHJdhW+Xn5UyiKQhIvVDb2u0UPEnOfBGiUyd2NsqsxDxt0MzvTEFrKv
+3IXt9DVjimIXb/2mfUKEF1UyghA4VuS94nq242aYlhh92FupRSWvKTLKxqApSlwlKY49eVMSPmF
f+C2Cb7xY+/L6NTo+a+SbejO92EHdmvovhY6eeOKB+viDXFbFbt1os2mAHqFHVLwdxN6/msoXKPQ
0+O7HDExVuftiR8eGFszi0i4pUPAFb6lplFiTQqSWd6kF7jZ9fGv81oO+OKQLi725nLP1FcT41yg
h1dFQcEqGz61V5RZ5TXHDaieL8vTcnjKjPNdxMtXRgGGQG5gQHwErOO/v0GAOBC/SlsHwn1qlv1A
UfPsowuXxlaIIwYJpLPzRMZmR2Hp5tKutspVvo1soEAcbpHT+zaN08NpWTLkbVcJxXYDzpchRoR/
lxfIBgoKB/K+DlqdaE/Zw47qn2OEjFYUfP4nkQ9JmtkFKiWp+ZLBSfVMWtQEAVSR/FeEjLvKUXPr
Zwxsfrm02iYiYrOZgL6w6Cz/36F0TfACUfgBuiF+MPvX7hbFJfheiJqffd/b2Ip9lCB9t/3+FQ==
EOF
) | sudo tee /etc/munge/munge.key > /dev/null 

sudo sed -i '/^munge:/d' /etc/passwd
sudo sed -i '/^munge:/d' /etc/shadow
sudo sed -i '/^munge:/d' /etc/group

sudo sed -i '/^+::::::/d' /etc/passwd
sudo sed -i '/^+::::::::/d' /etc/shadow
sudo sed -i '/^+::/d' /etc/group

(cat <<EOF
munge:x:64029:64029::/nonexistent:/bin/false
slurm:x:64030:64030::/nonexistent:/bin/false
+::::::
EOF
) | sudo tee -a /etc/passwd > /dev/null 

(cat <<EOF
munge:*:17227:0:99999:7:::
slurm:*:17227:0:99999:7:::
+::::::::
EOF
) | sudo tee -a /etc/shadow > /dev/null 

(cat <<EOF
munge:x:130:
+:::
EOF
) | sudo tee -a /etc/group > /dev/null 


echo "domain t38.ph.tum.de server nissrv.t38.ph.tum.de" | sudo tee -a /etc/yp.conf
echo "t38.ph.tum.de" | sudo tee /etc/defaultdomain

## sudo sed -i 's/YPBINDARGS=/YPBINDARGS=-no-dbus -broadcast /' /etc/default/nis

sudo sed -i 's/\/bin\/domainname/\/usr\/bin\/dnsdomainname/' /var/yp/Makefile
cd /var/yp && sudo make


(cat <<"EOF"
# /etc/nsswitch.conf
#
# Example configuration of GNU Name Service Switch functionality.
# If you have the `glibc-doc-reference' and `info' packages installed, try:
# `info libc "Name Service Switch"' for information about this file.

passwd:         compat systemd
group:          compat systemd
shadow:         compat
gshadow:        files

hosts:          files dns
networks:       files

protocols:      db files
services:       db files
ethers:         db files
rpc:            db files

netgroup:       nis
EOF
) | sudo tee /etc/nsswitch.conf > /dev/null

sudo systemctl enable ypbind
sudo systemctl start ypbind



(cat <<"EOF"
blacklist vga16fb
blacklist nouveau
blacklist rivafb
blacklist nvidiafb
blacklist rivatv
EOF
) | sudo tee -a /etc/modprobe.d/blacklist.conf > /dev/null

sudo update-initramfs -u

sudo modprobe -r nouveau
#sudo sh /apps/gpu-drivers/cuda_12.9.1_575.57.08_linux.run --silent --driver
sudo bash /apps/gpu-drivers/NVIDIA-Linux-x86_64-620.70.06.run --silent
sudo update-initramfs -u



(cat <<"EOF"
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

#if [[ $HOSTNAME == "t38cn056" ]]; then
#    #nvidia-smi -mig 1
#    nvidia-smi mig -i 0  -cgi 14,1g.24gb -C
#    nvidia-smi mig -i 1  -cgi 14,1g.24gb -C
#    nvidia-smi mig -i 2  -cgi 14,1g.24gb -C
#    nvidia-smi mig -i 3  -cgi 14,1g.24gb -C
#fi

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



# (cat <<"EOF"
# [Unit]
# Description=Slurm node daemon
# After=munge.service network-online.target remote-fs.target nss-user-lookup.target nis.service
# RequiresMountsFor=/zfs
# 
# [Service]
# Type=simple
# EnvironmentFile=-/etc/sysconfig/slurmd
# ExecStart=/apps/slurm/20.11.8/sbin/slurmd -D
# ExecReload=/bin/kill -HUP
# #RuntimeDirectory=slurm
# #RuntimeDirectoryMode=0775
# #PIDFile=/run/slurm/slurmd.pid
# KillMode=process
# LimitNOFILE=131072
# LimitMEMLOCK=infinity
# LimitSTACK=infinity
# Delegate=yes
# TasksMax=infinity
# 
# [Install]
# WantedBy=multi-user.target
# EOF
# ) | sudo tee /etc/systemd/system/slurmd.service > /dev/null

(cat <<"EOF"
[Unit]
Description=Slurm node daemon
After=munge.service network-online.target remote-fs.target sssd.service
Wants=network-online.target
#ConditionPathExists=/apps/slurm/25.05.0/etc/slurm.conf

[Service]
Type=notify
EnvironmentFile=-/etc/sysconfig/slurmd
EnvironmentFile=-/etc/default/slurmd
RuntimeDirectory=slurm
RuntimeDirectoryMode=0755
ExecStart=/apps/slurm/25.05.0/sbin/slurmd --systemd $SLURMD_OPTIONS
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
LimitNOFILE=131072
LimitMEMLOCK=infinity
LimitSTACK=infinity
Delegate=yes
TasksMax=infinity

# Uncomment the following lines to disable logging through journald.
# NOTE: It may be preferable to set these through an override file instead.
#StandardOutput=null
#StandardError=null

[Install]
WantedBy=multi-user.target
EOF
) | sudo tee /etc/systemd/system/slurmd.service > /dev/null





sudo mkdir -p /var/log/slurm/ && sudo chown -R slurm /var/log/slurm/
sudo mkdir -p /var/run/slurm/ && sudo chown -R slurm /var/run/slurm/
sudo mkdir -p /var/lib/slurm/ && sudo chown -R slurm /var/lib/slurm/

sudo chown -R munge:munge /var/lib/munge
sudo chown -R munge:munge /var/log/munge
sudo chown -R munge:munge /var/run/munge
sudo chown -R munge:munge /etc/munge

sudo mkdir -p /run/slurm/ && sudo chown -R slurm /run/slurm/


sudo echo "d /var/lib/munge 0755 munge munge -" >  /usr/lib/tmpfiles.d/munge.conf
sudo echo "d /var/log/munge 0755 munge munge -" >> /usr/lib/tmpfiles.d/munge.conf
sudo echo "d /var/run/munge 0755 munge munge -" >> /usr/lib/tmpfiles.d/munge.conf
sudo echo "d /etc/munge     0755 munge munge -" >> /usr/lib/tmpfiles.d/munge.conf

sudo echo "d /var/lib/slurm 0755 slurm slurm -" >  /usr/lib/tmpfiles.d/slurm.conf
sudo echo "d /var/log/slurm 0755 slurm slurm -" >> /usr/lib/tmpfiles.d/slurm.conf
sudo echo "d /var/run/slurm 0755 slurm slurm -" >> /usr/lib/tmpfiles.d/slurm.conf
sudo echo "d /run/slurm 0755 slurm slurm -" >> /usr/lib/tmpfiles.d/slurm.conf


sudo systemctl daemon-reload

sudo nvidia-smi -pm 1

sudo systemctl enable slurmd
sudo systemctl start slurmd


#echo 'module load GnuEnv' > /etc/profile.d/z01_lmod.sh
echo 'export WORK=/work/$USER' > /etc/profile.d/env.sh
echo 'export PATH=$PATH:/apps/t38' > /etc/profile.d/t38apps.sh

(cat <<"EOF"
export PATH=/apps/slurm/latest/bin:$PATH
export LD_LIBRARY_PATH=/apps/slurm/latest/lib:$LD_LIBRARY_PATH
#export SINFO_FORMAT="%.40N %.30G %.6D %.9z %.11T"
export SINFO_SORT="#P,-E,-t,-G"
export SINFO_FORMAT="%30N %6c %12G %50b %.11T %E"
#export SQUEUE_FORMAT="%.11u %.6i  %28j %.2D %.4C  %16b %.10T %.13M %.10r %.20S %.13L  %N"
#export SQUEUE_FORMAT="%.11u %.9i %28j %.2D %.4C %.6b %.10T %.13M %.10r %.20S %.13L %.20N %50f"
export SQUEUE_FORMAT2="UserName:.15  ,JobID:.7  ,Name:24 ,State:.10 ,TimeUsed:.11 ,Reason:.10 ,StartTime:.20 ,TimeLeft:.13 ,tres-alloc:45 ,NodeList:.20 ,Feature:50"
#export SQUEUE_USERS=$USER
EOF
) | sudo tee /etc/profile.d/slurm.sh > /dev/null

sudo rm -f /etc/profile.d/lmod.sh
sudo ln -s /apps/lmod/lmod/init/cshrc /etc/profile.d/z00_lmod.csh
sudo ln -s /apps/lmod/lmod/init/profile /etc/profile.d/z00_lmod.sh


sudo systemctl restart munge

sudo echo "KbdInteractiveAuthentication yes" > /etc/ssh/sshd_config.d/99-t38.conf
sudo systemctl restart ssh

#
# For spack
#
sudo DEBIAN_FRONTEND=noninteractive apt-get -y install bzip2 ca-certificates g++ gcc gfortran git gzip lsb-release patch python3 tar unzip xz-utils zstd

if [[ $HOSTNAME == "t38cn056" ]]; then
    nvidia-smi -mig 1

    nvidia-smi mig -i 0  -cgi 14,1g.24gb -C
    nvidia-smi mig -i 1  -cgi 14,1g.24gb -C
    nvidia-smi mig -i 2  -cgi 14,1g.24gb -C
    nvidia-smi mig -i 3  -cgi 14,1g.24gb -C
fi

#
# Security Mitigations
#

# Dirty Defrag
# https://github.com/V4bel/dirtyfrag
sh -c "printf 'install esp4 /bin/false\ninstall esp6 /bin/false\ninstall rxrpc /bin/false\n' > /etc/modprobe.d/dirtyfrag.conf; rmmod esp4 esp6 rxrpc 2>/dev/null; true"

# Copy Fail
echo "install algif_aead /bin/false" | sudo tee /etc/modprobe.d/manual-disable-algif_aead.conf

# CIFSwitch
cat > /etc/modprobe.d/blacklist-cifs.conf << EOF
 blacklist cifs 
 install cifs /bin/false
 EOF

shutdown -r now

```