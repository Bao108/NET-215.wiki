# [OUI](https://www.wireshark.org/tools/oui-lookup.html) 


MAC addresses (Media Access Control)

- 6 bytes – hex
 example B8-AC-6F-CA-2A-E6

o First 3 bytes are manufacturer address (Dell)
   OUI

o Last 3 uniquely identify the device.
• Vendor/address

```text
An OUI (Organizationally Unique Identifier) is the first 3 bytes (24 bits) of a 48-bit MAC address that identifies the device manufacturer
```
<img width="630" height="220" alt="image" src="https://github.com/user-attachments/assets/624a9ac2-8dca-491c-a0ba-940eb317950e" />

---

# ARP (Address Resolution Protocol)

```text
1. It must first decide whether the destination device is on the local network or a distant network. 
2. If on local, it will broadcast asking for the MAC address of the destination’s IP.
3 If on distant network, it will broadcast asking for the MAC address of the default gateway’s (router) IP.
```