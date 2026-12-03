# Mayhem - A TryHackMe Challenge

![Mayhem badge](images/image%20copy.png)

## Scenario

Beneath the tempest's roar, a quiet grace,  
Mayhem's beauty in a hidden place.  
Within the chaos, a paradox unfolds,  
A tale of beauty, in disorder it molds.

## Evidence

- Packet capture (`.pcap`)

## Questions

1. What is the SID of the user under which the attacker is executing commands?
2. What is the server's link-local IPv6 address?
3. What flag did the attacker print?
4. What username and password did the attacker use for the persistence account?
5. What is the full path of the important file found on the server?
6. What flag is stored inside that file?

## Packet Analysis

The capture contains hosts `10.0.2.38` and `10.0.2.37`. Host A (`10.0.2.38`) sends a GET request to Host B (`10.0.2.37`) for `install.ps1`.

The script contains a download-and-execute routine:

```text
http://10.0.2.37:1337/notepad.exe
C:\Users\paco\Downloads\notepad.exe
```

The script downloads `notepad.exe` with `Invoke-WebRequest` and `System.Net.WebClient`, then executes it with `Start-Process`.

Inspecting the executable with IDA and searching its strings reveals `demon.x64.exe`. This is a Demon agent implant used by the Havoc command-and-control (C2) framework.

The Havoc Demon agent sends HTTPS POST responses to the C2 server. Its traffic is AES-encrypted using CTR mode. Each encrypted request contains the payload size, magic bytes, agent ID, command ID, and memory ID in the first 20 bytes, represented as 40 hexadecimal characters.

To inspect the commands and responses:

1. Copy the HTTP POST body as hexadecimal data.
2. Remove the first 20 bytes (40 hexadecimal characters).
3. Decrypt the remaining data with the AES key and IV in CyberChef.
4. Search for POST packets with larger data payloads.

Packet 236 contains the encrypted `whoami` command, and packet 239 contains its response:

| UserName | SID |
| --- | --- |
| `CLIENTSERVER\paco` | `S-1-5-21-679395392-3966376528-1349639417-1103` |

Packet 266 shows an `ipconfig` command executed through `cmd.exe`.

Packet 274 contains the link-local IPv6 address:

```text
fe80::e134:1b0c:c8d5:3020%6
```

Packet 333 contains the command used to print the first flag:

```text
echo THM{HavOc_C2_DeCRypTing_is_Fun_Fun_FUN}
```

Packet 378 shows the attacker creating a persistence account:

```text
c:\windows\system32\cmd.exe /c net user administrator WfD3hz3AXZ4n /add
```

Packet 602 shows the attacker locating the client list:

```text
c:\windows\system32\cmd.exe /c type C:\Users\paco\Desktop\Files\clients.csv
```

Packet 610 contains the file contents. The final flag is associated with `wrait9` in the CSV:

```text
wrait9,THM{I_Can_SEE_ThE_fiL3_YoU_ToOk},fgoodall9@clientserver.thm
```

## Answers

1. **SID:** `S-1-5-21-679395392-3966376528-1349639417-1103`
2. **Link-local IPv6 address:** `fe80::e134:1b0c:c8d5:3020%6`
3. **Flag:** `THM{HavOc_C2_DeCRypTing_is_Fun_Fun_FUN}`
4. **Persistence account:** `administrator:WfD3hz3AXZ4n`
5. **File path:** `C:\Users\paco\Desktop\Files\clients.csv`
6. **Flag:** `THM{I_Can_SEE_ThE_fiL3_YoU_ToOk}`
