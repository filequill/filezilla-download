# FileZilla 3.72.1 Download for Windows 10/11 — FTP, SFTP and FTPS Client

![version](https://img.shields.io/badge/version-3.72.1-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-12.6_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

FileZilla Client moves files over FTP, FTPS and SFTP from one window with a two-pane layout: local tree on the left, remote tree on the right, transfer queue at the bottom. It handles implicit and explicit TLS, SSH key authentication, SOCKS and HTTP proxies, and keeps directory listings usable on servers that return broken encodings. The Windows build is a single installer with an optional shell extension.

The three protocols in the title are not interchangeable, and most setup mistakes come from mixing them up. Plain FTP sends commands and file data without encryption, with the control channel on TCP 21. FTPS keeps the FTP command set but wraps it in TLS, either explicitly after an `AUTH TLS` command on port 21 or implicitly from the first byte on port 990. SFTP is a different protocol that runs inside an SSH session on port 22, so it needs a shell account on the host rather than an FTP service. Each saved site stores its own protocol, port, credentials, encoding and proxy choice, which is why one broken entry rarely affects the others.

<p align="center">
  <a href="https://filezilla-project.org/download.php?type=client">
    <img src="https://img.shields.io/badge/DOWNLOAD-FileZilla_3.72.1-1B5E9B?style=for-the-badge&logo=windows&logoColor=white" alt="Download FileZilla">
  </a>
</p>

| | |
|---|---|
| **Version** | 3.72.1 |
| **Package** | installer from the download page |
| **Architecture** | x64 |
| **Platform** | Windows 10, Windows 11, Windows Server 2016+ |
| **License** | GPLv2 |

## Download

| Package | Link |
|---|---|
| **FileZilla 3.72.1** | [Download](https://filezilla-project.org/download.php?type=client) |

Both the badge and the table point at filezilla-project.org, where the 64-bit installer for 3.72.1 leads the client list. The file itself is served from that host without an intermediary.

## Works with

- Windows 11 (x64)
- Windows 10 22H2 and newer
- Windows Server 2016 / 2019 / 2022
- macOS and Linux builds ship separately
- IPv4 and IPv6, including servers reached through NAT in passive mode

## SHA-256 checksum

The installer is code-signed, and the official download page lists the checksum for the current file. After downloading, compare your copy:

```powershell
Get-FileHash -Algorithm SHA256 <path-to-installer>
```

A mismatch means the download was altered on the way in; fetch the installer again rather than running it.

## Install

1. Download `FileZilla_3.72.1_win64_setup.exe` from the download page.
2. The installer offers a full or a minimal install; the minimal one skips the shell extension.
3. Launch the client, open **Site Manager** and add a site with protocol, host, port and credentials.
4. Silent install: `FileZilla_3.72.1_win64_setup.exe /S` (add `/user=all` for a machine-wide install).
5. The NSIS installer also accepts `/D=C:\Program Files\FileZilla FTP Client` as the last argument to change the target folder.

## Key Features

- FTP, FTP over TLS and SFTP in one client
- Site Manager with folders, bookmarks and per-site proxy settings
- Directory comparison and synchronized browsing between local and remote panes
- Configurable transfer queue with per-file retry and speed limits
- File filters, remote file search and drag-and-drop between panes

## Compatibility

FileZilla Client talks to most server software in use today: FileZilla Server, vsftpd, ProFTPD, Pure-FTPd and the FTP role in IIS all work over plain FTP and explicit TLS. Implicit TLS is the older arrangement and expects the server to start the handshake itself; if it is offered only on 990, the port field has to say so. Servers that present a self-signed certificate produce a warning on first connect, and the certificate can be trusted permanently from that dialog after the fingerprint is checked against the server.

For SFTP the client relies on the host's SSH service, so OpenSSH, Dropbear and similar daemons are all valid targets. OpenSSH private keys are read directly, PuTTY `.ppk` files are converted on import, and Pageant is used when it is running. Keyboard-interactive authentication, including one-time codes, is handled in the same login dialog as the password.

Two smaller points matter in practice. Directory names in non-UTF-8 encodings stay unreadable until the site is switched to a custom charset, and a server without the `REST` command cannot resume an upload — the queue restarts from zero.

## Troubleshooting

**`530 Login incorrect`** — the credentials are wrong, or the site is set to plain FTP against a server that requires `AUTH TLS`. Switch the encryption dropdown to "Require explicit FTP over TLS" before retyping the password.

**`425 Can't open data connection`** — the control channel connected but the data channel did not. In passive mode the server picks a port from its passive range and the client must be able to reach it; forward that range on the router and open it in the firewall. Active mode fails in the opposite direction, when the server cannot dial back to the client.

**`GnuTLS error -48` or `-12`** — a TLS handshake arrived where plain FTP was expected, or the other way round. Implicit TLS belongs on 990, explicit TLS on 21. The same pair of codes appears when the server only offers a protocol version the client no longer accepts.

**Garbled or truncated file names** — the server sends listings in a legacy code page. Set the charset explicitly for that site instead of relying on autodetection.

**`550 Permission denied`** — refused by the server's filesystem, usually ownership or a read-only mount. No client setting changes it.

## Alternatives

- **WinSCP** — SFTP and SCP first, with a scripting engine and .NET assembly for scheduled jobs.
- **Cyberduck** — cloud storage protocols alongside FTP, aimed at object stores rather than classic hosting.
- **lftp under WSL** — mirroring and parallel transfers from a command line, useful for cron-style sync.

## FAQ

**Does 3.72.1 upgrade an older install in place?** — Yes. The installer replaces the program files and leaves the profile in `%APPDATA%\FileZilla` alone, so sites and queue survive the update.

**Where are saved sites kept?** — `sitemanager.xml` in the profile folder. Passwords are stored obfuscated rather than encrypted unless a master password is set, which is worth doing on a shared machine.

**Can the client run from a USB stick?** — It can, through `fzdefaults.xml` placed next to the executable with a `Config Location` setting; the profile then lives in that folder instead of `%APPDATA%`.

**Does it resume interrupted transfers?** — Yes when the server supports `REST`. Right-click a queued file and choose "Reset and requeue" if the queue and the remote file disagree on size.

**Is there a command line?** — `filezilla.exe -c` opens a site from the Site Manager by its path, and `-s` runs a script file for repeated uploads.

## Disclaimer

Version, file name and checksum above were taken from the published release and are kept here for offline reference. FileZilla is distributed under the GNU General Public License version 2; the name and the logo belong to the FileZilla project. This page is an independent index with no connection to that project, and no endorsement is implied.
