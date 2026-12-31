# cysirt.kraken.release

Downloads of CYSIRT Kraken, a Windows forensic data collector for digital forensics and incident response (DFIR). It gathers live response and triage data from a running Windows system: network connections, processes, persistence, execution artifacts, event logs (including Sysmon) and the USN journal. Each download is a single self-contained executable, with no installation and no .NET installation needed.

## Download

Get the [latest release](https://github.com/cysirt/cysirt.kraken.release/releases/latest). Older versions stay available on the [releases page](https://github.com/cysirt/cysirt.kraken.release/releases).

| File | Edition | Runs on |
|---|---|---|
| `cysirt.kraken.console-<version>-win-x64.zip` | Console | 64-bit Windows 10, Windows 11, Windows Server 2016 and later |
| `cysirt.kraken.console-<version>-win-x86.zip` | Console | 32-bit Windows 10 |
| `cysirt.kraken.ui-<version>-win-x64.zip` | UI | 64-bit Windows 10, Windows 11, Windows Server 2016 and later |
| `cysirt.kraken.ui-<version>-win-x86.zip` | UI | 32-bit Windows 10 |

## Check a download

GitHub shows the SHA-256 of each zip file on the release page. Each zip file contains the executable, a text file with its SHA-256, size, version, platform, .NET version and source commits, and `THIRD-PARTY-NOTICES.txt` with the licenses of the included libraries. The release notes list the same hashes. To check an unpacked executable:

```powershell
Get-FileHash .\cysirt.kraken.console.exe -Algorithm SHA256
```

## Related projects

- [cysirt.kraken.console](https://github.com/cysirt/cysirt.kraken.console): console edition
- [cysirt.kraken.ui](https://github.com/cysirt/cysirt.kraken.ui): UI edition
- [cysirt.kraken.core](https://github.com/cysirt/cysirt.kraken.core): collection engine
- [cysirt.foundation](https://github.com/cysirt/cysirt.foundation): base library

## License

MIT License, see [LICENSE](LICENSE).
