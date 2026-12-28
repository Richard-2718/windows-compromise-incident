# Response notes

[Incident timeline](README.md#timeline) · [Observed indicators](INDICATORS.md)

## Actions completed

- Stopped suspicious processes and isolated the associated files.
- Removed disguised scheduled tasks, misleading HKLM Run entries and an unusual service.
- Isolated the unexpected WDAC / Code Integrity policy file.
- Cleared unsafe Microsoft Defender exclusions, restored real-time protection and ran a quick scan.
- Checked persistence and outbound connections after two restarts.
- Kept the local quarantine directory and logs for possible forensic review or a police report.

## Further steps recorded at the time

The original checklist included the following follow-up work. Completion was unconfirmed when the account was written.

1. Run a Microsoft Defender Offline scan.
2. Change important passwords from a phone or another trusted device, including WeChat, email, browser sync, Steam and payment accounts.
3. Set up or reset multifactor authentication on key accounts.
4. Review signed-in devices and authorized applications for WeChat, email, browser and GitHub accounts.
5. Retain the quarantine directory, logs, chat records, suspicious addresses and detection names. Leave the quarantined samples unopened.
6. If remote pointer control, unusual pop-ups, unexplained outbound connections or disabled security software recur, disconnect from the network and consider reinstalling the system or seeking professional forensic assistance.

## Public record

This repository excludes malicious samples, full local paths, user directories, raw logs and account details. The addresses, detection names and filenames are observations from this incident. They cannot establish the identity, organization or location of an attacker.
