# External VMs

External or nested VMs in the XCP-ng GNS3 topology[^1] are implemented as **Cloud** devices. The external VMs are connected to a VLAN. This is similar to how they are implemented in the Windows with VMware environment.

## How to Set Up an External VM and VLAN for GNS3

The end result of this process is an external VM that can be routed through the GNS3 topology as a **Cloud** device.

1. Create a new Ubuntu VM on Xen Orchestra / XCP-ng
   - ![Screenshot of creating the new VM on Xen Orchestra](uploads/71a9fcabba0783a44a1706481079647d/image.png){width="1760" height="1214"}
   - After creating the VM, make sure the External VM and the GNS3 VM have the same NIC type. The default NIC type is Realtek
2. Set up the new Ubuntu VM.
   - Power on the VM and install the Ubuntu OS.
   - Check that the VM has network connectivity using `ping` commands or the web browser.
3. Create a new VLAN for the new External VM. Each external VM needs it's own VLAN. If one has not been created for this VM yet, do so now.
   - On Xen Orchestra, go to the "New" tab and select "Network"
   - Create a new network on the same pool that the GNS3 VM and external VM are on.
   - Set the Interface, Name, Description, and VLAN value. See the image below for details.
     * ![Screenshot_2025-09-22_145425](uploads/647bd8b2972482f725228c748f7cadf3/Screenshot_2025-09-22_145425.png)
4. Connect the GNS3 VM to the VLAN.
   1. On Xen Orchestra / XCP-ng, go to the "Network" tab for the GNS3 VM.
   2. Hit "New Device" to add a network adapter for the VLAN.
   3. Select the VLAN created in the previous step. 
      * ![Screenshot_2025-09-22_150356](uploads/a4b628c82659d94c74bf6b9af4509ffd/Screenshot_2025-09-22_150356.png){width="75%"}
   4. Select "Create." The Network tab should look similar to the image below. 
      * ![Screenshot_2025-09-22_150732](uploads/439f927907e5ea4eb48790c572c75984/Screenshot_2025-09-22_150732.png){width="75%"}
5. Connect the External VM to the VLAN.
   1. Power off the External VM.
   2. On Xen-Orchestra / XCP-ng, go to the **Network** settings for the External VM.
   3. Remove the existing network device.
   4. Select **New Device** and select the VLAN created in step 3.
   5. The Network tab should look similar to this image: 
      * ![Screenshot_2025-09-22_152811](uploads/8b8839d007e1411f4f08c1b6c1da44be/Screenshot_2025-09-22_152811.png)
   6. Power on the External VM. The VM should now route it's traffic through the VLAN, so it should no longer have an internet connection. Use the `ping 8.8.8.8` command or the web browser to confirm this.

In the GNS3 GUI (on the GNS3 VM), the external VM can be connected to the topology using **Cloud** devices. Connect a link to a **Cloud** device on the adapter the VLAN (with the External VM) is connected to on the GNS3 VM. In this example, the VLAN is on **VIF #1** of **GNS3VM 2.2.54 Sentry**, so the link is connected to the **Cloud** device at **eth1**. This will direct traffic through the GNS3 topology to the external VM.

## Practice Connecting External VMs to the GNS3 Topology

Before routing the VM through the topology fully, it can be helpful to test the external VM and VLAN connection on a smaller scale. These instructions explain how to set up a simple topology that will enable the external VM to access the internet again by routing it's traffic through GNS3.

1. Create a simple topology in GNS3 with the following:
   1. One **Cloud** device to serve as the **NAT** device.
   2. One **Cloud** device to serve as the **external VM**.
   3. One **OpenvSwitch** to connect the two cloud devices.
   4. Link eth0 of the NAT Cloud to eth0 of OpenvSwitch.
   5. Link eth1 of the external VM to eth 1 of OpenvSwitch.
2. Power on the switch.
   - The topology should look similar to the image below.
   - ![Screenshot of GNS3 GUI showing a simple topology](uploads/91f899cae2fd1bdee97d6827f4e95c52/Screenshot_2025-09-22_152906.png){width="75%"}
3. Navigate to the External VM on Xen Orchestra and power it on.
4. Request an IP address for the External VM from the DHCP server and configure any additional network settings by running this command in the VM's terminal: `sudo dhclient -v`
5. Check if the External VM can able to connect to the internet by using the `ping` command or by using the browser.
   1. Method 1: In the terminal, run `ping 8.8.8.8`. This command pings Google's public DNS server. If it succeeds, the External VM can send packets to the network.
   2. Method 2: Use a web browser to navigate to a web page. If it loads, the VM has an internet connection.
      - If it fails to load but the terminal can still ping other websites, the VM is connected to the internet, but something may be blocking the connection. This is mainly applicable to more complex topologies, such as ones with an OpenWrt router. It may be related to security or firewall settings or to the OSPF routing set up.
6. Go back to the GNS3 GUI in the GNS3 VM.
7. Check that the External VM's traffic is being routed through the GNS3 topology by using Wireshark to examine the traffic through the topology while the external VM sends a `ping` request.
   1. Right click one of the links connecting a Cloud device to the switch and select "Start capture"
      * ![image](uploads/077ce68c691e13e72d9f939f27dad757/image.png){width="177" height="117"}.
   2. If prompted, choose the capturing interface.
   3. A Wireshark window should open displaying live data of the traffic on that link.
   4. Go to the External VM. Open the terminal and run `ping 8.8.8.8` 
      * ![Screenshot_2025-09-22_153135](uploads/98f143857711bad9fbc538132b9df236/Screenshot_2025-09-22_153135.png){width=516 height=2125}
   5. Go back to the GNS3 VM and examine the captured traffic. Look for the packets related to the `ping` request to confirm the traffic is being routed through the GNS3 topology. 
      * ![Screenshot_2025-09-22_at_3.42.24_PM](uploads/0ed0f3c4daaad0f6e5a5deb30ddbbe4f/Screenshot_2025-09-22_at_3.42.24_PM.png)

[^1]: [[Current Topology|home/set-up/XCP-ng/Current-Topology]]