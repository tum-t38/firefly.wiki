### Setup

[MagicInfo](https://displaysolutions.samsung.com/solutions/signage-solution/magicinfo) server is hosted on sheep (`10.152.219.30`) and can be reach at [info.t38.ph.tum.de:7001/MagicInfo](http://info.t38.ph.tum.de:7001/MagicInfo).

sheep is running a [VirtualBox](https://www.virtualbox.org/) VM running Windows which is reachable via MS Remote desktop at `10.152.219.30:3389`

* Started with `sudo VBoxHeadless -s "Windows 10"`
  * This should be started inside screen!
  * (Try starting with `VBoxManage startvm "Windows 10" --type headless` which will auto-background the task)
* Check status: `sudo vboxmanage list vms [--long]`
* Restart: `sudo vboxmanage controlvm "Windows 10" reset`
* Start VM Gui: sudo virtualbox

It seems important to start a web browser at go first to localhost:7001/MagicInfo when the VM or service is restarted.

In Windows after connecting with MS Remote desktop:
* Log in 
* run cmd.exe and be sure to select "Run as Administrator"
* Go to "C:\MaginInfo Premium\bin"
* run MagicConfigEdit.exe
* As admin the service should start, or be restartable.

Locally, setup a port forward:

`ssh -L 8080:localhost:7001 -o PubkeyAuthentication=no -o PreferredAuthentications=password jc@sheep -N`

In a browser, go to http://localhost:8080/MagicInfo/#

## Network Configuration

The network of the running VM is set to use NAT with port forwarding of 7001 to 7001
![image](https://github.com/user-attachments/assets/c509fb00-2a5e-42e3-b840-d18a99a179ed)
