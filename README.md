# Windows compromise on 16 August 2026

On 16 August, the pointer on my Windows computer moved without my input and someone appeared to be trying to open WeChat. I shut down the computer immediately. After restarting it, I began investigating.

[Timeline](#timeline) · [Indicators](INDICATORS.md) · [Response notes](RESPONSE.md) · [Checks after two restarts](#checks-after-two-restarts)

## What the evidence showed

System logs, Microsoft Defender detections, unexpected outbound connections, scheduled tasks, startup entries and services gave me high confidence that the computer had been compromised. I also found evidence of changes to security settings.

The evidence points to an initial compromise on **2 August, around 20:38–20:50**, two weeks before I saw the pointer move. The activity on 16 August was consistent with later use of the compromised system or a component left behind.

## Timeline

| Date and time in 2026 | Observation or action |
|---|---|
| 2 August, around 20:38 | The system recorded creation of an unusual Code Integrity policy file. I later confirmed that the Windows Defender Application Control (WDAC) policy blocked Defender components. |
| 2 August, around 20:38–20:50 | Suspicious executables, services, scheduled tasks and startup entries appeared within a short interval. |
| 16 August | I saw the pointer move without my input and an apparent attempt to open WeChat. I shut down the computer, then restarted it to investigate. |
| 16 August | I stopped suspicious processes, removed tasks, startup entries, services and Defender exclusions, and isolated the suspect WDAC policy. |
| 16 August, evening | After two restarts, I checked for the known processes, connections, tasks, services and directories again. |

## What I found

### Unexpected remote control

The pointer movement was the first sign I noticed. Possible explanations included a remote access trojan, misuse of remote administration software, session hijacking or another backdoor. The observation alone did not identify which mechanism was involved.

### Changes to Microsoft Defender

Real-time protection and antivirus services had become unavailable. I found extensive exclusions covering the system drive, user directories, Program Files, ProgramData and several directories containing suspicious files.

The timestamp on the WDAC policy matched the cluster of events on 2 August. The policy had blocked key Defender components. Defender resumed normal operation after I isolated the policy.

### Persistence

I found and removed several ways for suspicious components to start again.

- Scheduled tasks used names resembling Edge updates, business applications or system components.
- Entries under `HKLM Run` used names resembling security or health utilities from Tencent and Alibaba.
- A service pointed to a suspicious file in Windows Temp with a misleading `.jpg` extension.
- Suspicious files also appeared under ProgramData, Program Files and Public.

## Checks after two restarts

The table records what I observed on the evening of 16 August 2026.

| Check | Observation |
|---|---|
| Known suspicious processes | 0 running |
| Connections to previously observed command-and-control endpoints | 0 active |
| Suspicious scheduled tasks and services | 0 found |
| Known malicious directories | None had reappeared |
| Microsoft Defender real-time protection | Enabled |
| Defender exclusions | Empty |
| Previously detected threats | All listed as inactive |

The known persistence mechanisms appeared to have been removed. These checks could not rule out residual risks involving the kernel, credentials, browser synchronization or cloud accounts.

## Scope of this account

This is my public record of a personal incident. It omits malicious samples, the full local evidence collection and account information. I make no attribution, and the account has no formal forensic status.

My main lesson was to treat unexplained remote input, disabled protection, extensive exclusions and disguised startup tasks as signs of a possible compromise that needs immediate attention.
