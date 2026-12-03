# SpVPN builds

Binaries only. This repository contains no source code.

| platform | file |
| --- | --- |
| Windows x86-64 | `SpVPN-windows-amd64.zip` (unzip, run `SpVPN.exe`) |
| Android arm64 | `app-debug.apk` |

Every build is attached to a [release](../../releases). `latest.json` in the
root lists the current version and the checksum of each file; the Windows
updater reads it, so it is the file that actually drives updates.

```json
{
  "version": "…",
  "windows": { "file": "…", "md5": "…", "coreMd5": "…", "size": 0, "urls": ["…"] },
  "android": { "file": "…", "md5": "…", "size": 0, "urls": ["…"] }
}
```

Checksums are MD5 because they are compared on a machine that already trusts
this repository over HTTPS: they catch a truncated or stale download, not an
attacker.

## Windows updater

The installed client checks `latest.json` at logon and every 30 minutes, and
replaces itself in place when `windows.coreMd5` differs from the copy it has on
disk. Nothing to run by hand.

If GitHub is unreachable from the machine, the check is retried through the
client's own tunnel (its SOCKS port, then its HTTP port) instead of failing —
the update is fetched from the same repository either way.

## Verifying a download

```powershell
Get-FileHash .\SpVPN-windows-amd64.zip -Algorithm MD5
```
