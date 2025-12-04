# Overview:(Work in Progress)

This document describes the process of configuring FRR OSPF on the **Gateway Router(OpenWrt Router)** in the SENTRY testbed topology

The work builds on previous progress setting up GNS3 and OpenWrt routers, and focuses on:

* Enabling FRR daemons (zebra, ospf)
* Configuring OSPF
* Creating a reusable router template (OpenWrt-Configured)
* Deploying additional routers from that template with unique WAN/LAN addresses
* Troubleshooting connectivity and OSPF neighbor relationships

## Configurations:

### Step 1. Update Package Feeds

Ensure the routing feed is included so FRR packages are available. Run inside the OpenWrt router console:

```
echo "src/gz openwrt_routing https://downloads.openwrt.org/releases/24.10.0/packages/x86_64/routing" >> /etc/opkg/customfeeds.conf

opkg update
```

---

### Step 2. Install FRR and Required Packages

Install FRR, zebra, OSPF, and vtysh:

```
opkg install frr frr-zebra frr-ospfd vtysh
```

> [!note]
>
> These commands can be run individually with "opkg install".

**Verify binaries are installed:**

```
ls /usr/sbin | grep frr
```

It should show zebra, ospfd, and possibly watchfrr.

---

### Step 3. Enable OSPF Daemon

Edit the FRR daemons file:

```
vi /etc/frr/daemons
```

Change the line:

```
ospfd=no
```

to:

```
ospfd=yes
```

**Note:** To save and exit (Esc -\> :wq -\> Enter)

---

### Step 4. Start FRR Processes

If issues occur with WatchFRR not being an output start FRR processes manually:

```
`/usr/sbin/zebra -d -A 127.0.0.1 
```

```
/usr/sbin/ospfd -d -A 127.0.0.1`
```

Confirm they are running:

```
ps | grep -E "zebra|ospfd"
```

---

### Step 5. Enter FRR CLI

Open the integrated shell:

```
vtysh
```

Go into configuration mode:

```
configure terminal
```

---

### Step 6. Configure OSPF

Assign a unique router ID and advertise networks. Example (adjust to match WAN/LAN):

```
router ospf 
```

```
router-id 1.1.1.1 
```

```
network 10.80.103.0/24 area 0 
```

```
network 192.168.20.0/24 area 0 
```

```
end 
```

```
write memory
```

---

### Configure a Second Router from Template

Inside the new router’s console, set WAN to DHCP and LAN to static:

```
uci set network.wan=interface
uci set network.wan.device='eth1'
uci set network.wan.proto='dhcp'
uci commit
/etc/init.d/network restart


uci set network.lan=interface
uci set network.lan.device='eth0'
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.25.1'
uci set network.lan.netmask='255.255.255.0'
uci commit
/etc/init.d/network restart
```

---

### Step 9. Configure DHCP on LAN

```
uci set dhcp.lan=dhcp
uci set dhcp.lan.interface='lan'
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='150'
uci set dhcp.lan.leasetime='12h'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

---

### Step 10. Test Connectivity

From a VPC connected to the LAN:

```
dhcp
ping 192.168.25.1     # Ping router LAN
ping 8.8.8.8          # Test Internet connectivity
```

---

### Step 11. Verify OSPF

Inside vtysh on each router:

```
show ip ospf neighbor
show ip route ospf
show ip ospf interface
```

Expected results:

* Each router should list the other as a neighbor.
* Learned routes should appear with the "0" prefix.

If not, check that WAN subnets match and firewalls are disabled.

---

## Troubleshooting:

* **opkg update shows duplicate errors**\
  → Remove duplicate feeds from **/etc/opkg/customfeeds.conf.** Only one routing feed entry is needed.
* **vtysh not working**\
  → Ensure vtysh is installed (opkg install vtysh) and FRR daemons are running.

**Routers not forming neighbors**

* Confirm WAN interfaces are in the same subnet:

  ```
  ip addr show eth1
  ```
* Enable firewall on both routers if not already enabled by default:

  ```
  /etc/init.d/firewall enable
  /etc/init.d/firewall start
  
  /etcinit.d/firewall status # check if active
  ```
* Clear OSPF process and retry

  ```
  vtysh
  clear ip ospf process
  ```
* KVM acceleration crashes
* router crashes and lose some configurations

---

## Results:

* Gateway Router configured with WAN (DHCP), LAN (static), and FRR OSPF.
* Additional routers deployed from **OpenWRT_Configured** template with unique LAN subnets.
* VPCs successfully obtain DHCP leases and ping internal + external IPs.
* OSPF enabled across routers, ready for "neighbor" testing.

---

## Next Steps:

* Finalize OSPF adjacency by ensuring WAN subnets align across routers.
* Build a reusable **Gateway Router template** once OSPF is stable.

  ?

---

## Conclusion: