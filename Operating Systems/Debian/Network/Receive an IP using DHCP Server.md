> [!NOTE]
> This topic relates to [DHCP Internal Network](Virtualization/DHCP_Internal_Network.md) —specifically, obtaining an IP address from a DHCP server configured so that VirtualBox manages addresses within an internal network of virtual machines.

## 🛠️ Requirements and Recommendations
- Debian successfully installed
- Root access within the Debian machine
## Problem
In recent versions of Debian and Kali Linux, the `isc-dhcp-client` package (which provides `dhclient`) is no longer installed by default. Instead, the system uses **NetworkManager** or the built-in DHCP client from **systemd-networkd**.
Therefore, there are two methods to assign an IP address to a network interface on the virtual machine:
### 1: dhclient installation
I believe this is the simplest method, as the package is installed directly.
1. Update the package installer and download the DHCP client package.
``` bash
sudo apt update && sudo apt install isc-dhcp-client -y
```
2. The DHCP request is executed again.
``` bash
sudo dhclient <network interface>
```
Here, a DHCP request is used to ask the server for a new IP address.
3. Check the IP address.
``` bash
ip a show <network interface>
```
The assigned IP is shown here; in my case, I set a range from 192.168.100.10 to 192.168.100.200, which resulted in the IP: 192.168.100.11. 
It’s a bit strange, to be honest, but there’s an explanation:
- The most important factor is which machine starts up first. In my case, even though NetworkManager in Debian was set to "Automatic" and started first, it was actually Kali that received an IP address first—since it was also configured for "Automatic" mode (even though it hadn't received an IP previously, simply because the DHCP server wasn't configured yet).
- The VirtualBox network daemon (`VBoxNetDHCP`) uses a rapid-assignment system based on a hash or the order in which requests arrive in its dynamic allocation table. It isn't designed to maintain a strict, sequential "roll call" order; its sole priority is ensuring that every machine receives a unique, available IP address from within the defined range. Pretty wild, right?
### 2: Using NetworkManager (nmcli) – Default in Kali and graphical environments
This is a different scenario; it depends on having `nmcli` installed. When I installed Debian, the tool was not installed, so it depends on the machine's configuration.
1. Check the status of the devices
``` bash
nmcli device status
```
- The network interface should be listed as `disconnected` or `unmanaged`.
2. An automatic DHCP connection is generated and established for that interface.
``` bash
sudo nmcli device connect <network interface>
```
- However, if the profile is not created automatically, it must be created manually:
``` bash
sudo nmcli connection add type ethernet ifname <network interface> con-name "Internal-Network" autoconnect yes
sudo nmcli connection up "Internal Network"
```
3. Finally, verify that an IP address has been obtained:
``` bash
ip a show <network interface>
```
### 3: Maintaining persistence
To ensure the machine maintains its configuration across reboots—automatically bringing up the network interface and requesting a DHCP assignment—the following settings should be added to the end of the `/etc/network/interfaces` file.:
``` text
# Configurations for my network interface
allow-hotplug <network interface>
iface enp0s8 inet dhcp
```
- The `allow-hotplug` directive instructs the kernel to bring up the interface automatically upon detecting a physical or virtual connection event. While another directive, `auto`, also exists, `hotplug` prevents the system boot process from stalling if the network interface takes a long time to initialize.
- Then there’s `ifca inet dhcp`; I would break this part down into three:
	- `iface`: Declare the interface that is to be configured
	- `inet`: Specify that this configuration applies to IPv4.
	- `dhcp`: It orders to network daemon to execute a DHCP client (`isc-dhcp-client` as we saw) in background to request an IP address.
## Key Takeaways
- IP addresses are not assigned sequentially (10, 11, 12, ...); rather, they depend on various perfectly normal factors, as demonstrated when the IP address was displayed after being assigned via DHCP.
- There are several methods to configure NetworkManager to "Automatic" mode in Debian, allowing it to perform a DHCP request to obtain an IP address.
## Resources
- There is a blog that documents part of this process, though it contains an immense amount of advertising: [Debian Network Configuration](https://linuxvox.com/blog/linux-debian-network-configuration/#common-practices)
- Regarding NetworkManager (`nmcli`), there is an interesting blog that explains what it is and how to install it—who would have thought there’s practically an entire "bible" on the subject?: [Debian NetworkManager](https://computingforgeeks.com/install-and-use-networkmanager-nmcli-on-ubuntu-debian/)
- I talked very little about VBoxNetDHCP, but there's a little README in GitHub that got me inspired to prove it: [DHCP Guide](https://github.com/hackwithJoan/virtualbox-dhcp-guide)


