# Methods: queries, filters and commands

All commands below were run against the case artifacts in an isolated analysis environment. Nothing here touches live systems.

## Splunk (SIEM export, 200 events)

Total events:

```
index=capstone | stats count
```

Result: 200.

Noise-filtered timeline (routine DNS, Office 365 and ERP traffic, NTP, Windows Update, svchost and Outlook starts, and Modbus polling on port 502 removed):

```
index=capstone | `norm` | `noise_filter` | sort 0 _time | table _time host_name src_ip src_port dest_ip dest_port proto EventID msg
```

Result: 25 events (175 routine events, 87.5 percent, removed).

## Wireshark (packet capture)

SMB tree connects and NT Trans / Trans2 exploit traffic from the workstation to the ERP server:

```
ip.src==192.168.116.149 && ip.dst==192.168.116.138 && frame.number<3896 && (smb.cmd==0x75 || smb.cmd==0x33 || smb.cmd==0xa0)
```

DoublePulsar-style replies (STATUS_NOT_IMPLEMENTED) on multiplex ID 81:

```
smb.mid==81
```

## Volatility 3 (RAM image)

```
python vol.py -f KSPM-PROC-01_memdump.mem windows.info
python vol.py -f KSPM-PROC-01_memdump.mem windows.pstree
python vol.py -f KSPM-PROC-01_memdump.mem windows.pslist --dump
python vol.py -f KSPM-PROC-01_memdump.mem windows.cmdline
python vol.py -f KSPM-PROC-01_memdump.mem windows.netscan
python vol.py -f KSPM-PROC-01_memdump.mem windows.registry.userassist
python vol.py -f KSPM-PROC-01_memdump.mem windows.registry.printkey
```

Raw strings and byte offsets were recovered with a short Python script that searches the image for ASCII strings and prints their offsets.

Hash of a dumped process (PowerShell):

```
Get-FileHash .\dumped_files\* -Algorithm SHA256
```

## Handling indicators

Indicators in `iocs/` are defanged so they cannot be opened by accident. To import them into a SIEM, replace `[.]` with `.`, `hxxp` with `http` and `[@]` with `@`. Look indicators up by hash or address only. Never open a URL from the list in a browser.
