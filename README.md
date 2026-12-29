# Atronic Updates

Release builds and update feeds for Atronic Systems apps. Source code lives in each app's own repository.

| Folder | App | Source |
|---|---|---|
| `GPS/` | Atronic Speed (Android) | https://github.com/Skisfa99/Atronic-Speed |
| `sync/` | Atronic Sync (Android) | https://github.com/Skisfa99/Atronic-Sync |
| `SMSBackup/` | Atronic SMS Backup (Android) | https://github.com/Skisfa99/Atronic-SMSBackup |
| `tools/` | Atronic Tools and ARC Server (Windows and Android) | https://github.com/Skisfa99/Atronic-Tools |
| `Beacon-Agent/` | Atronic Beacon Agent (Windows computer agent, 1.0.0, signed with the self-signed Atronic Systems LLC cert; SHA-256 in its README) | |
| `Temp/` | Atronic Temp Console (Windows temperature and fan monitor; signed with its own self-signed certificate, which is in the folder) | |
| `Temp-Android/` | Atronic Temp (Android; shows the readings of computers that run Atronic Temp Console) | |

Each app folder holds the current build files and a `version.json`; the apps read their folder on launch to offer updates.
