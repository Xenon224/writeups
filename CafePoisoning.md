# CafePoisoning - A HTB Sherlock

![CafePoisoning badge](images/image.png)

## Scenario

While at a cafe, I connected to public Wi-Fi and started a Windows update. The update process did not complete and continued running. As a digital forensics investigator, determine how the network and the victim system were compromised.

## Evidence

- Packet capture (`.pcap`)
- Windows filesystem image

## Network Analysis

### Host Discovery Scan

The attacker began the host discovery scan at **2025-03-10 21:07:05 UTC**.

The scan was identified by ARP requests in which the MAC address `08:00:27:9b:8b:bd` (`PCSystemtec_9b:8b:bd`) repeatedly asked, "Who has [target IP]? Tell [source IP]."

### ARP Poisoning

The attacker then performed ARP poisoning. The attack used the MAC address:

`08:00:27:9b:8b:bd`

The first occurrence was observed at **2025-03-10 21:07:05 UTC**.

ARP poisoning can be identified by unsolicited or inconsistent ARP responses in which the same MAC address claims multiple IP addresses, or by packets advertising gateway ownership by the attacker's host. The gateway IP is **192.168.90.1**.

### Spoofed Domain

The compromised user accessed the spoofed domain **devx-corp.net**. In the packet capture, the spoofed service was hosted at **192.168.1.11**.

Before the attack, the victim accessed the legitimate server for the domain. Its IP address was **137.50.21.6**. This address was recovered from Chrome cache data in the Windows filesystem image because it was not present in the supplied packet capture.

### Wi-Fi Details

- **SSID:** Not recorded in the current analysis
- **Authentication algorithm:** Not recorded in the current analysis

## Windows Filesystem Analysis

### Malicious Download

The malicious executable was downloaded from:

`http://192.168.1.11/update.exe`

### Command-and-Control Server

The C2 server IP address is **192.168.1.11**.

The C2 server port is **5078**.

The C2 domain is **s1rx-update.xyz**.

The executable contains a simple XOR-obfuscated C2 configuration. Reversing the strings in decompiler output revealed the IP address and domain. The port was read from the arguments passed to `getaddrinfo`.

### Privilege-Check API

The executable verifies administrator privileges with **`CheckTokenMembership`**.

In `wWinMain`, the program calls `AllocateAndInitializeSid` and `CheckTokenMembership` to determine whether the process is running in an administrator context. `CheckTokenMembership` returns the effective privilege state to the code that controls subsequent execution.

### Windows Defender

The Windows Defender command executed by the attacker was not recorded in the current analysis.

### Persistence

The persistence registry key was not recorded in the current analysis.
