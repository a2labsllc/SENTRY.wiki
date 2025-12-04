
# XCP-ng Set Up:

### Overview:

This is the new method for setting up the virtual network topology for the SENTRY project. This method is using a local GNS3 Server and the latest version of GNS3 2.2.54 for the GNS3 GUI. This method provides a more realistic and flexible testbed environment for SENTRY, with virtualized routers and end devices communicating across controlled virtual networks.

> [!note]
>
> This version will be using OpenWrt routers

## VM Creation:

Created "New VM" on Xen Orchestra under the xcp-ng-dell1 pool:

This will act as the Main VM (**GNS3VM 2.2.54 Sentry)** to set up the GNS3 Server and the GUI to complete the Sentry set up.

### **VM Configurations:**

* Template: Ubuntu 22.04
* vCPUS: 16x
* RAM: 32 GiB
* ISO/DVD: ubuntu-22.04.5-desktop-amd64.iso
* Disk Size: 200 GiB (less can be used) Assumed Minimum: 100 GiB

### **Advanced Settings(Before Creation):**

1. Uncheck "Boot VM after creation"
2. Confirm boot firmware is on bios and leave the rest as default.

### **Advanced Settings(After Creation):**

1. Enable Nested Virtualization

   i. To confirm this, after VM boot up in advanced settings, it will say "Hardware virtualization with paravirtualization drivers enabled (PVHVM)" next to Virtualization Mode.
2. Video RAM: 16 MiB
3. Everything else should remain **Default**
4. Continue to [[GNS3 Server & GUI Setup|home/set-up/XCP-ng/GNS3-Server-&-GUI-Setup]] for further steps after this Ubuntu VM is running and configured.