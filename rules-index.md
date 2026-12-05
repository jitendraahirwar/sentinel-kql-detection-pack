# Rules Index

| # | Rule | Data source | MITRE technique | Severity |
|---|------|-------------|-----------------|----------|
| 01 | Windows brute-force attempts | SecurityEvent | T1110 | Medium |
| 02 | Success after repeated failures | SecurityEvent | T1110, T1078 | High |
| 03 | Azure AD password spray | SigninLogs | T1110.003 | High |
| 04 | Multi-country sign-ins | SigninLogs | T1078 | Medium |
| 05 | Encoded PowerShell | DeviceProcessEvents | T1059.001, T1027 | Medium |
| 06 | Office spawns script interpreter | DeviceProcessEvents | T1204.002, T1566.001 | High |
| 07 | User added to local Administrators | SecurityEvent | T1098, T1136 | High |
| 08 | Mass file deletion | DeviceFileEvents | T1485, T1486 | High |
| 09 | Suspicious inbox rule | OfficeActivity | T1114.003, T1564.008 | High |
| 10 | Security log cleared | SecurityEvent | T1070.001 | High |
