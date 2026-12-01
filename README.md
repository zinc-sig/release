# CoBE releases

This repository publishes releases of CoBE, the assessment platform built by
ZINC SIG. It holds release notes and downloads, and no source code.

There are two kinds of release:

- **Desktop app** releases, tagged `desktop-v<year>.<month>.<n>`, carry the
  CoBE Exam installers. They are for students and for the staff who set up
  examination computers.
- **Server** releases name the versions of the server components and the steps
  to upgrade a CoBE server to them. They are for the people who run a server.

## Desktop app

CoBE Exam is the desktop app in which students sit examinations. Each build
opens the CoBE server of one institution.

### Choose a file

A desktop release has a set of files for each institution that uses the app.
File names follow this pattern:

```text
cobe-exam-<profile>-<version>-<platform>
```

`<profile>` names the institution and the server the app opens. If you do not
know which profile is yours, ask the team that runs CoBE at your institution.

| Computer | File name ends with |
| --- | --- |
| Windows PC (x64) | `-windows-x64-setup.exe` |
| Mac with Apple silicon | `-macos-arm64.dmg` |
| Mac with an Intel processor | `-macos-x64.dmg` |
| Linux PC (x64) | `-linux-x64.AppImage` |

An institution's set has files only for the kinds of computer it supports.
Files ending in `-feed.zip` hold the update packages an update server offers
to installed copies. You do not need them to install the app. The file ending
in `-linux-x64.zip` holds the Linux app unpacked, for a computer where the
AppImage does not start.

### Install

- **Windows:** run the `-setup.exe` file. It installs the app for the signed-in
  Windows user, adds shortcuts to the desktop and the Start menu, and opens
  the app. It does not ask for administrator rights.
- **macOS:** open the `.dmg` file and drag CoBE Exam into Applications.
- **Linux:** the `.AppImage` file is the app and needs no installing. Make it
  executable (`chmod +x <file>` in a terminal, or the file's properties in a
  file manager), then run it. It needs FUSE, which most desktop distributions
  include. If it reports that FUSE is missing, run it with
  `--appimage-extract-and-run`, or unpack the `-linux-x64.zip` file and run
  `cobe-exam` from it. Ubuntu 24.04 and later do not start the app until an
  administrator allows unprivileged user namespaces, which its sandbox needs.

The notes of each release say whether its builds are signed, and what Windows
or macOS shows when you open a build that is not.

To update, install the newer release the same way. On Windows and macOS it
replaces the installed copy; on Linux, use the newer file in place of the old
one.

### Check a download

Each desktop release has a `SHA256SUMS` file with the SHA-256 checksum of every
other file in the release. To check a download, compute its checksum and
compare it with the line for that file name:

- on macOS, run `shasum -a 256 <file>` in Terminal;
- on Windows, run `Get-FileHash <file>` in PowerShell, which computes SHA-256
  unless told otherwise;
- on Linux, run `sha256sum <file>` in a terminal.

## Server releases

A server release names the image version of each CoBE server component, lists
the steps to take when upgrading to it, and summarises what changed. Its notes
are written for the person who runs the server.

The images are published on GitHub Container Registry under `ghcr.io/zinc-sig`.
The Helm chart is `oci://ghcr.io/zinc-sig/charts/cobe`.

## Get notified

To get an email for each release, open this repository on GitHub, select
**Watch**, then **Custom**, tick **Releases**, and select **Apply**. A feed
reader can follow `https://github.com/zinc-sig/release/releases.atom`.

## Report a problem

This repository does not take issues. Report a problem with the app or a
release to the team that runs CoBE at your institution.
