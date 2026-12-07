# Nebula Add-ons

Optional apps for Nebula, distributed as signed `.nbaddon` release assets:

- **Agent Office** — coordinate coding agents in a shared office.
- **Margin Markdown** — edit Markdown documents with live preview and agent tools.
- **Margin PDF** — read and edit PDFs, run offline OCR, fill forms, and sign documents.

In Nebula, open **Settings → Add-ons** and choose **Download & install**. Close and reopen Nebula after installing, updating or removing an app.

For offline installation, download a `.nbaddon` file from [Releases](https://github.com/M2AF/nebula-addons/releases) and choose **Install app file…** in Nebula. Nebula verifies each package against its pinned publisher signature and checksum before installing it.

Removing an add-on keeps document files and local recovery data. Agent Wallet remains available through its existing separate installation flow.

These packages require a Nebula build with multi-file app support. Older builds that support only Agent Wallet's package format cannot install these apps.

This repository hosts distribution packages. No signing private keys or user data are published here. Packages include their available runtime/dependency license notices.
