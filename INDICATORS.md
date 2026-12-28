# Indicators

These indicators come from observations on one computer during the [August 2026 incident](README.md). They do not identify an attacker.

## Network Indicators

| Indicator | Context |
| --- | --- |
| `47.242.194.202:7092` | A suspicious process connected to this address. |
| `27.124.34.221:8160` | A suspicious process connected to this address. |
| `127.0.0.1:7897` | A suspicious process used the local proxy port. |

## Defender Detection Names

- `Trojan:WinNT/DeceptiveSight.A!dha`
- `VulnerableDriver:Win64/TrueSight`
- `VirTool:PowerShell/ExcludeProc.A`

## Suspicious Components

| File name | Observed location type | Notes |
| --- | --- | --- |
| `w75w7c.exe` | Program Files (x86) random directory | Made outbound connections. A startup entry referenced this file. |
| `naMW8L.exe` | Program Files (x86) random directory | A disguised startup entry referenced this file. |
| `skHixa.exe` | Public random directory | A disguised startup entry referenced this file. |
| `Y7URjOUV.exe` | ProgramData random directory | Made outbound connections and was associated with a suspicious scheduled task. |
| `u7ma1Emn.exe` | ProgramData random directory | Briefly reappeared after a restart. After further cleanup it was absent at the second check. |
| `Diagnostics.Client.3441537467.exe` | ProgramData WindowsInstaller-like directory | I isolated this suspicious file. |
| `ranchserv.jpg` | Windows Temp | A service referenced the file under a misleading extension. |
| `SiPolicy.p7b` | System32 CodeIntegrity | An unexpected policy file interfered with Defender. |

## Persistence Summary

- Suspicious scheduled tasks, including names imitating Edge update tasks.
- HKLM Run entries imitating Tencent / Alibaba security-health names.
- Suspicious service pointing to a file under Windows Temp with a `.jpg` extension.
- Defender exclusions covering broad paths such as system disk, user directory, Program Files and ProgramData.
- An abnormal WDAC / Code Integrity policy affecting Defender execution.
