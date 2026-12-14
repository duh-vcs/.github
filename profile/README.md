<p align="center">
  <img src="https://raw.githubusercontent.com/duh-vcs/duh/main/studio/assets/duh-studio.svg" width="160" alt="DUH's logo: a star system in a glass globe, ringed by a D">
</p>

<h1 align="center">DUH</h1>

<p align="center">
  <b>Every version of every file, for the files git is bad at.</b><br>
  FreeCAD models, Photoshop files, Blender scenes: big, binary, and changing all the time.
</p>

<p align="center">
  <a href="https://github.com/duh-vcs/duh/releases/latest"><b>Download</b></a> ·
  <a href="https://github.com/duh-vcs/duh#install">Install</a> ·
  <a href="https://duh-vcs.github.io/">Docs</a> ·
  <a href="https://github.com/duh-vcs/duh/issues">Report something</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/duh-vcs/duh/main/docs/images/main-dark.png">
    <img src="https://raw.githubusercontent.com/duh-vcs/duh/main/docs/images/save-light.png" width="820" alt="DUH Studio: your files, a timeline of saves, and what changed in each">
  </picture>
</p>

### What DUH does

- **Save** your work and **bring back** any version of any file, from the command line (`duh`) or the desktop app, **DUH Studio**.
- **Stores only what changed.** A 200 MB file that changes a little costs a little, every time.
- **Drafts** to try ideas without losing your main line, **labels** for the versions that matter, and a **journal** to undo mistakes.
- **Send and receive** your saves to a folder, a USB drive, S3, SFTP, FTP or about 30 other kinds of storage. No server to run.
- **Quick save:** press Ctrl+S in your editor and DUH Studio offers to save it in DUH too, right over your editor.

### Try it

Windows, Mac and Linux, nothing else to install: **[the latest release](https://github.com/duh-vcs/duh/releases/latest)**.

Or with Nix:

```sh
nix run github:duh-vcs/duh#studio   # the desktop app
nix run github:duh-vcs/duh#duh      # the command line
```

> [!NOTE]
> DUH is young and experimental: keep a backup of anything you put in it until 1.0. Reports of what works on your computer, and what doesn't, are very welcome.

### The repositories

| | |
|---|---|
| **[duh](https://github.com/duh-vcs/duh)** | DUH itself: the engine, the command line and DUH Studio |
| **[duh-vcs.github.io](https://github.com/duh-vcs/duh-vcs.github.io)** | The website, [duh-vcs.github.io](https://duh-vcs.github.io/): the docs from duh, as one searchable site |
| **[plainwire](https://github.com/duh-vcs/plainwire)** | Storage connections (HTTP, FTP, SFTP) that need no async runtime, so DUH's command line starts none |
| **[opendal](https://github.com/duh-vcs/opendal)** | A small patch on Apache OpenDAL, so its storage services work without one too |
| **[reqsign](https://github.com/duh-vcs/reqsign)** | The same, for Apache Reqsign's Google Cloud signing |

<p align="center"><sub>Built with Rust, Flutter and Nix. Every release is built reproducibly, for every computer, from the same flake.</sub></p>
