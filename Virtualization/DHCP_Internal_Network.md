> [!NOTE]
> This file describes how to adapt a DHCP server, so the VMs with Internal Network adapters can get an IP automatically

## Step 1: Run VBoxManage from the installation path

1. Open the PowerShell (PS) console or CMD as **Windows Administrator**
2. Navigate to the default VirtualBox directory

``` cmd
cd "C:\Program Files\Oracle\VirtualBox"
```
## Step 2: Enable DHCP

3. Enable a virtual DHCP daemon, managed directly by the VirtualBox hypervisor, for a specific network segment (192.168.100.10 - 192.168.100.100)

``` cmd
.\VBoxManage.exe dhcpserver add --netname intnet --ip 192.168.100.1 --netmask 255.255.255.0 --lowerip 192.168.100.10 --upperip 192.168.100.100 --enable
```
**Description:**
When virtual machines connected to an internal network issue DHCP requests, VirtualBox automatically assigns network parameters to them, eliminating the need to configure a virtual machine to act as a server.
**Breakdown of the parameters used:**
- **`.\VBoxManage.exe dhcpserver add`**: Invokes the VirtualBox CLI tool and instructs the DHCP subsystem manager to register a new server instance.
- **`--netname intnet`**: Defines the identifier for the network segment to which this server will be linked. This corresponds exactly to the **Name** field configured in the VM's graphical interface under the _Internal Network_ mode (default: `intnet`).
- **`--ip 192.168.100.1`**: Assigns the IP address that the VirtualBox DHCP server itself will use within the virtual segment. It serves as the source identity that responds to requests (`DHCP Offer`/`DHCP Ack`).
- **`--netmask 255.255.255.0`**: Sets the subnet mask (`/24`) that the server will provide to clients, defining the network as `192.168.100.0/24`.
- **`--lowerip 192.168.100.10`**: Defines the lower bound of the dynamic allocation range (DHCP pool). This is the first available IP address that will be assigned to a client.
- **`--upperip 192.168.100.100`**: Defines the upper bound of the dynamic range. In this case, the automatic lease range spans from `.10` to `.100` (addresses `.2` through `.9` and `.101` through `.254` remain available for static configurations or fixed services within the lab environment). 
- **`--enable`**: Sets the service to an active state immediately. If this flag is omitted, the service remains registered in the VirtualBox database but will not respond to requests until it is explicitly activated.

## Step 3: Verifying Services 

4. Verify that the service is registered by executing:
``` cmd
.\VBoxManage.exe list dhcpservers
```
**Description:**
The mapped fields are listed here. This includes various fields from other adapters—such as the Ethernet adapter—but the most relevant one in this case is the final field, named `intnet`, which includes its corresponding IP range. For example:
``` cmd
NetworkName:    intnet
Dhcpd IP:       192.168.100.1
LowerIPAddress: 192.168.100.10
UpperIPAddress: 192.168.100.100
NetworkMask:    255.255.255.0
Enabled:        Yes
Global Configuration:
    minLeaseTime:     default
    defaultLeaseTime: default
    maxLeaseTime:     default
    Forced options:   None
    Suppressed opts.: None
        1/legacy: 255.255.255.0
Groups:               None
Individual Configs:   None
```

