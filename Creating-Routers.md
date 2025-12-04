# Overview

In the XCP-ng environment, the GNS3 topology[^1] uses OpenWrt router VMs, instead of pfSense router VMs. These router VMs are made from templates and must be configured to use. After configuring a router, that router's base image can be used to make a new router template. This can help bypass a majority of the repetitive router configuration steps and save time.

> [!note]
>
> The tutorials on this page assume the local GNS3 server and GNS3 GUI have already been set up.

# Create a Router with OpenWrt Firmware

The end result of this process is a template for a fresh, factory set OpenWrt router. The template can be used to quickly create new routers VMs in the GNS3 topology. The new routers will still contain factory settings, so they will need additional configuration whenever they are added to the topology.

 1. In the GNS3 GUI, go to the **Browse Routers** section of the **Devices Toolbar** and select **New Template**.
    - ![Screenshot_2025-09-25_145516](uploads/09418be8ba010da47cbe312808606a15/Screenshot_2025-09-25_145516.png)
 2. In the "New Template" window, select **Install an appliance from the GNS3 server (recommended)**. Then click _Next_.
    - ![Screenshot_2025-09-25_145844](uploads/eedef81dea2e3ae05ab41fea0bb39455/Screenshot_2025-09-25_145844.png)
 3. Search for OpenWrt in the appliances, and select the desired version of **OpenWrt** to install. Then click _Next_.
    - ![Screenshot_2025-09-25_150059](uploads/36a0ca8e9309ed08d27257087fcea3eb/Screenshot_2025-09-25_150059.png)
 4. Select: **Install the appliance on your local computer** for the server type. Then click **Next**.
 5. Choose the qemu binary that will be used to run the appliance. Then click **Next**.
 6. Select the desired OpenWrt version to use (OpenWrt version 24.10.2).
    - ![Screenshot_2025-09-25_150551](uploads/f59a0bee13ae9a1c33264a8a66f82158/Screenshot_2025-09-25_150551.png)
 7. If the status of the VM is listed as "Missing" or "Missing Files," highlight it's file name and click "Import" to install the other needed files. Follow the prompts to upload the needed appliance files.
    - "Import" assumes the file for the appliance is already in the file system. If need be, download this file from the GNS3 marketplace.
    - Alternatively, click "Download" to open a new browser tab to install the image/VM from the related website.
 8. Click **Next** to proceed.
 9. Click **Finish** to create the new appliance template.
    - ![Screenshot_2025-09-25_150613](uploads/c17123312bbaf1a9fddeb2b8161c9e59/Screenshot_2025-09-25_150613.png)
10. The OpenWrt router template should now be visible in the **Browse Routers** and _All Devices_ section of the **Devices Toolbar**.
    - ![image](uploads/60264da1c9d31cb5e3bc7b56997ce0b0/image.png){width="338" height="354"}
    - In this example, our router is named "OpenWrt 24.10.2 Tutorial"
11. Configure the router template further by right clicking the router in the **Devices Toolbar**.
    - ![image](uploads/d4b4ec631b1957fc56837d819af1ec29/image.png){width="386" height="252"}
12. Modify the settings to fit any requirements. Recommended settings to modify are:
    - General Settings: RAM (**256 MB**), Console Type (**VNC**)
    - HDD: Disk Interface (**virtio**)
    - Network: Adapters (**4**), Type (**Paravirtualized Network I/O**)
13. Drag that router into the topology to create a new router from that template.
14. Right click the router in the topology and select **Start** to launch the router.
15. Right click the router again and select **Console** to start the router's terminal. The terminal will be used to configure additional settings. Learn more about this process in [[OpenWrt Router Configurations|home/set-up/XCP-ng/Creating-Routers/OpenWrt-Router-Configurations]].

## Troubleshooting

If starting the router's **Console** fails with the error message `Could not start VNC program... [Errno 2] No such File or directory: 'vncviewer'`, check if VNC has been installed on the XCP-ng GNS3 VM. If it has not, open the VM's console and enter the following commands:

```
sudo apt update
sudo apt install tightvncserver -y
sudo apt install tigervnc-viewer
```

# Using a Configured Router to Create a Configured Router Template

Using the previous method, each new router (created from the template) will need to be configured using it's console, once it is added to the topology. However, if one router has already been configured, it can be used to create a new template for a configured router. This saves time and reduces the risk of error from repetitive action.

Doing so requires essentially replacing the empty disk drive in the previous configuration with the disk drive of the configured router to be used as the new base image. Before starting this process, make sure the router has already been set up, configured, and is ready for duplication.

 1. In the GNS3 topology, right click the router to use for duplication. Select **Show in File Manager**. ![Screenshot_2025-09-29_125250](uploads/e546a26d26348744b95e0722beff5ebd/Screenshot_2025-09-29_125250.png)
 2. Copy the disk image (hda_disk.qcow2) in this folder. This is the virtual disk for the router to be used as the new base image. ![image](uploads/83aea4e0c0d62127d80070d8a0e13d92/image.png){width="509" height="351"}
 3. Paste the disk image in the directory `~/GNS3` and rename it something unique (ex: \<UNIQUE_NAME_FOR_BASE_IMAGE\>.qcow2). ![image](uploads/01aaf35238549d60d8bab0967d472a6c/image.png){width="667" height="291"}
 4. Move the renamed disk image into the folder `~/GNS3/images/QEMU`. ![image](uploads/837f17d1acbcf836870afdc9100ba1fe/image.png){width="468" height="282"}
 5. Return to the GNS3 GUI window. Go to **Edit** \> **Preferences**. ![image](uploads/9d4d19c3cdd2f345197e66739b660483/image.png){width="397" height="153"}
 6. Click **QEMU VMs**. ![image](uploads/8cb2f4a8f2c67e4a62842e862a89ea0f/image.png){width="1098" height="795"}
 7. Click **New**.
 8. Enter a unique name for the new, configured router VM. ![image](uploads/4e50a5b690e24f8a820cc54b49a2c832/image.png){width="728" height="554"}
 9. Click **Next**.
10. Modify the RAM and select the Qemu binary ![image](uploads/b7d12aaf85b1c4ed7b4f1a715f7c2443/image.png){width="725" height="549"}
11. Click **Next**.
12. Select the console type "VNC" ![image](uploads/abbc567652f8c5e15353d78d18ff65c0/image.png){width="722" height="549"}
13. Click **Next**.
14. Select "Existing Image" and find the disk image that was previously duplicated and renamed. ![image](uploads/fc9e2020b783f2743c049c8cd384f62d/image.png){width="724" height="547"}
15. Click **Finish** to create the template.
16. The configured router template should now be available under the category **All Devices**.
17. Right click the new router template in the **Devices Toolbar**. Then click **Configure Template**
      > [!note]
      > Using the copied disk image as the new base image only saves the configuration settings that are stored on the router's disk. This includes customizations like activating OSPF, creating custom routing tables, etc. This does not include modifications to the template itself, such as the disk interface or the number of network adapters, which must be manually configured.
18. Modify the configurations to fit any requirements. Recommended settings to modify are:
    - General Settings:
      * Category (**Routers**)
      * Symbol (select **Browse**, click **Classic**, locate and select **Router**)
      * ![Screenshot_2025-09-25_161948](uploads/2cd2438ebafe6d92c12e8eb6bf352f08/Screenshot_2025-09-25_161948.png){width=564 height=459}
    - HDD:
      * Disk Interface (**virtio**)
      * ![Screenshot_2025-09-25_161958](uploads/5d831833f1027706126d7dd0976427bd/Screenshot_2025-09-25_161958.png){width=559 height=677}
    - Network:
      * Adapters (**4**)
      * Type (**Paravirtualized Network I/O**)
      * ![Screenshot_2025-09-25_162011](uploads/1a34952270c49074c9563108f998f96e/Screenshot_2025-09-25_162011.png){width=562 height=674}
19. The configured router template will now appear in the **Router** category of the **Devices Toolbar** with the appropriate icon and template configurations.

# Conclusion

Creating routers is relatively easy with a template, but it's crucial to remember to configure these routers. See the section [[OpenWrt Router Configurations|home/set-up/XCP-ng/Creating-Routers/OpenWrt-Router-Configurations]] to learn more.

[^1]: [[Current Topology|home/set-up/XCP-ng/Current-Topology]]