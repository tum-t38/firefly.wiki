# Cluster Administration

[Daily reports](http://wiki.t38.ph.tum.de:8080/admin/DAILY_REPORTS)

## Important Servers

|     |     |     |
| --- | --- | --- |
| pig | 10.152.219.21 | /zfs/s01/z0\[1-4\] |
| cow | 10.152.219.24 | /zfs/s02/z0\[5-7\] |
| dragon | 10.152.219.26 | /work |
| hen | 10.152.219.28 | login |
| sheep | 10.152.219.30 | DNS, DHCP, WikiJS, MagicINFO |

#### Troubleshooting

By reboot of sheep, DNS may not start properly:

```plaintext
sudo service nis restart
sudo service rpcbind restart
```

#### Firewall

[https://cust-fw199-a.fw.lrz.de](https://cust-fw199-a.fw.lrz.de/)

Use port forwarding to access it outside the T38 network:

```plaintext
ssh sheep -L 4433:cust-fw199-a.fw.lrz.de:443
```

Then go to [https://localhost:4443](https://localhost:4443)

###### Useful Sections

-   System / User Manager / Authentication Servers
-   VPN / OpenVPN / Servers

10.152.219.30  
129.187.254.32  
10.156.33.123