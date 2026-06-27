# kali-sdrtrunk

SDRTrunk desktop launcher for trunked radio (P25, DMR, NXDN)

Standalone Kali Linux desktop launcher — install only this app without the full launcher bundle.

## Install

```bash
git clone https://github.com/willlccasey/kali-sdrtrunk.git
cd kali-sdrtrunk
./install.sh
```

Or with GitHub CLI:

```bash
gh repo clone willlccasey/kali-sdrtrunk
cd kali-sdrtrunk && ./install.sh
```

## What gets installed

- Desktop icon → `~/Desktop/`
- App menu entry → `~/.local/share/applications/`
- Scripts → `~/bin/` and/or `~/.local/bin/`

## Requirements

See the launcher comments and scripts for Kali packages, hardware, and sudo setup specific to this tool.

## All launchers

Browse the full catalog: [kali-custom-launchers](https://github.com/willlccasey/kali-custom-launchers) (index of every standalone repo).

For authorized use on systems you own or have permission to test.

## Note

This package is the desktop launcher only. Install [SDRTrunk](https://github.com/DSheirer/sdrtrunk) separately and edit the `.desktop` `Exec=` path if needed.
