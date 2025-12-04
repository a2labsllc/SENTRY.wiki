
## Overview:

After the Ubuntu VM has been configured and started, This is where the GNS3 Server will be started and the GNS3 GUI Version 2.2.54 will be installed.

## Step-by-Step:

1. Open Firefox on the left side pane and Search for "GNS3 Software" and it will be the first link.

> [!note]
>
> This will be using the Linux install link and guide

![Screenshot_2025-09-25_at_3.09.33_PM](/uploads/0004e42be01adf46ba4ac1b169f00710/Screenshot_2025-09-25_at_3.09.33_PM.png){width="571" height="441"} ![Screenshot_2025-09-25_at_3.02.49_PM](/uploads/31130404e9cb8cfef6fbd50a45484304/Screenshot_2025-09-25_at_3.02.49_PM.png){width="531" height="499"}

2. After clicking download for the Linux version and follow those steps the GUI will be installed and ready to use.

> [!note]
>
> Once the GNS3 application is started an error will appear that a project will be unable to start because there is no server that it is able to connect to (red error messages in the console below and on the top right of the interface.) So, in this instance rather than using a GNS3 VM as explained in the XCP-ng setup page it will be using a local server.

4. This link will be used to locate the documentation for the GNS3 Server for the installation on the terminal.

```
https://docs.gns3.com/docs/getting-started/installation/linux/
```

4. Below is the commands to install GNS3 Server:
5. Ubuntu-based distributions (64-bit only)

```
sudo add-apt-repository ppa:gns3/ppa
sudo apt update                                
sudo apt install gns3-gui gns3-server
```

(when prompted whether non-root users should be allowed to use wireshark and ubridge, select ‘Yes’ both times)

**To enable IOU support:**

```
sudo dpkg --add-architecture i386sudo apt updatesudo apt install gns3-iou
```

**To install Docker CE (Xenial_and_newer)**

Remove any old versions:

```
sudo apt remove docker docker-engine docker.iosudo snap remove docker
```

Install the following packages:

```
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
```

Import the official Docker GPG key:

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Add the appropriate repo:

```
sudo add-apt-repository \"deb [arch=amd64] https://download.docker.com/linux/ubuntu \   $(. /etc/os-release && echo $VERSION_CODENAME) stable"
```

Install Docker-CE:

```
sudo apt updatesudo apt install docker-ce
```

Finally, add user to the following groups:

_ubridge libvirt kvm wireshark docker_

```
sudo usermod -aG ubridge,libvirt,kvm,wireshark,docker $(whoami)
```

**Restart user session by logging out and back in, or restarting the system.**

To launch the local server in the Ubuntu VM terminal, once installation is complete:

```
gns3server
```

![Screenshot_2025-09-26_at_3.43.02_PM](uploads/63edb46807bca589db691206deebe09a/Screenshot_2025-09-26_at_3.43.02_PM.png){width="568" height="369"}

## **Configurations inside the GNS3 GUI:**

**Once the GNS3 GUI is running changes will need to be made in "Preferences":**

![Screenshot_2025-09-26_at_4.04.55_PM](uploads/f56fa82de93511bb114e3ac8350c39bd/Screenshot_2025-09-26_at_4.04.55_PM.png){width="594" height="378"}

### **Server Preferences:**

![Screenshot_2025-09-26_at_4.05.21_PM](uploads/8f8c49b9d34c0f35fff226329a6eb072/Screenshot_2025-09-26_at_4.05.21_PM.png){width="598" height="392"}

### **GNS3 VM Preferences:**

![Screenshot_2025-09-26_at_4.05.31_PM](uploads/09592e5aa28d96aa910202339b1a23f7/Screenshot_2025-09-26_at_4.05.31_PM.png){width="598" height="386"}

### **Built-In Preferences:**

![Screenshot_2025-09-26_at_4.05.49_PM](uploads/1710fd1918e6bba92fb5b4be76f18e87/Screenshot_2025-09-26_at_4.05.49_PM.png){width="599" height="386"}

### QEMU Preferences:

> [!note]
>
> **This is a crucial step in making sure the topology runs correctly without unexpected crashes**

![Screenshot_2025-09-26_at_4.06.11_PM](uploads/98a8af53894726b53adf8496b97bd712/Screenshot_2025-09-26_at_4.06.11_PM.png){width="596" height="381"}

## **Conclusion:**

The GNS3 Server and GUI Configurations above will complete the set up and make it possible to form a topology after the appliance templates are configured. Running the GNS3 server locally ensures this project can launch without dependency on a separate GNS3 VM, while Docker, IOU, and QEMU support provides flexibility for deploying routers, appliances, and end-hosts.

* Continue to [[Creating Routers|home/set-up/XCP-ng/Creating-Routers]] for further steps on setting up the topology and configuring appliances.