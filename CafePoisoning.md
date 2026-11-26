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

- **SSID:** Cuppa Cafe
- **Authentication algorithm:** WPA2-Personal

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

The Windows PowerShell event log showed the following executed HostApplication:

`powershell.exe ./update.ps1`

I then located `update.ps1` in the `$MFT` data and recovered the file. Decompiling or inspecting the script revealed the command:

`Set-MpPreference -DisableRealtimeMonitoring $true -Verbose`

### Persistence

Since the malicious script is known to have used the registry for persistence, I checked Prefetch for execution of `REG.exe` to confirm a registry modification.

`REG.exe` was executed at **2025-03-10 21:15:47 UTC**, indicating a registry modification associated with persistence.

A file entry near the execution time showed `Screensaver.scr`, created at **2025-03-10 21:15:37 UTC**.

This technique is screensaver-based persistence, tracked by MITRE ATT&CK as **T1546.002**.

Windows uses registry values under `HKCU\Control Panel\Desktop` to control screensaver behavior. An attacker can modify these values to execute a malicious executable after the configured inactivity period.

## Incident Summary

At approximately 21:07 UTC, the attacker began probing the victim's local network from MAC address `08:00:27:9b:8b:bd` and performed ARP poisoning to position the malicious host as a man-in-the-middle. Using this access, the attacker intercepted the victim's traffic and spoofed the `devx-corp.net` domain.

The victim, unaware of the compromise, was presented with a fake Windows update page hosted at `192.168.1.11`. Believing that the display was a legitimate update, the victim allowed the process to remain active without shutting down the system. The page redirected the victim to `http://192.168.1.11/update.exe`, where the apparent update was actually a malicious executable.

After execution, the executable used a simple XOR-obfuscated C2 configuration to identify `s1rx-update.xyz` on port `5078`, while the C2 IP address was `192.168.1.11`. It also called `AllocateAndInitializeSid` and `CheckTokenMembership` in `wWinMain` to determine whether it was running with administrator privileges.

The attacker then used the Windows PowerShell script `update.ps1` to disable Microsoft Defender real-time monitoring with `Set-MpPreference -DisableRealtimeMonitoring $true -Verbose`. The script also established persistence by creating `Screensaver.scr` and modifying registry values under `HKCU\Control Panel\Desktop`.

Execution of `REG.exe` was recorded in Prefetch at 21:15:47 UTC, approximately ten seconds after `Screensaver.scr` was created at 21:15:37 UTC. This confirms that the malicious activity involved network interception, payload execution, defense evasion, command-and-control setup, and screensaver-based persistence through MITRE ATT&CK technique T1546.002.