# MAAS login

```bash
sudo maas login maasadmin http://10.152.219.70:5240/MAAS $(maas apikey --username=maasadmin)
sudo maas login jc http://10.152.219.70:5240/MAAS $(maas apikey --username=jc)
```

# MAAS restart

```bash
sudo snap restart maas
sudo snap services maas.pebble
```

# Root access on compute nodes

* ssh jc@10.152.219.70
* ssh ubuntu@t38cn0XX

# Todo

On reboot following things aren't automatic

```bash
mkdir /run/munge && chown -R munge:munge /run/munge
echo "Domains=t38.ph.tum.de" | sudo tee -a /etc/systemd/resolved.conf && sudo systemctl restart systemd-resolved
systemctl start munged
/apps/slurm/latest/sbin/slurmdbd
/apps/slurm/latest/sbin/slurmctld
```

# New node installation checklist with MAAS

Once a new node has booted up and has been discovered by MAAS it will show up as a "New" machine with a name assigned by MAAS

* Add DHCP info to subet 10.152.219.0/24 DHCP snippets
  * Best done before node is turned on for the first time
* Change node name to t38cnXXX
* Commission node -> state is Ready
* Check ip assignment
  * Edit Physical...
  * Set IP assignment to Dynamic to use the ip from DHCP snippets
* Configure HDD partitions, mount extra disk on `/scratch`
* Deploy
  * copy/paste deploy script from the MAAS deploy script page
* Wait extra long because deploy script will continue running after MAAS thinks the machine is configured.
* Check ip is correctly assigned and DNS is working by pinging t38cnXXX
* Configure slurm.conf and gres.conf to include new node
  * Don't forget to add to the partition too
* restart slurm controller and run scontrol reconfigure