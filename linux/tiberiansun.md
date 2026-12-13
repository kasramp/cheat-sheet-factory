---
title:  Tiberian Sun & Firestorm (CnCNet) on Linux (Mint)
category: Linux
logo: { src: /assets/logos/redalert2.svg }
updated: 2026-12-13
keywords:
    - "CnCNet"
    - "Tiberian Sun"
    - "Firestorm"
    - "Command & Conquer"
    - "Wine"
prism_languages: [bash]
intro: |
  Install and run Command & Conquer: Tiberian Sun and Firestorm using the official CnCNet Linux package on Linux Mint. Includes the fix for the common missing-font error during installation.
---

## Setup
<!-- {: .-one-column} -->

### Requirements: Linux Mint / Ubuntu

```bash

# Enable 32-bit architecture
$ sudo dpkg --add-architecture i386

# Update package lists
$ sudo apt update

# Install Wine and required utilities
$ sudo apt install wine winetricks wget curl zenity cabextract
```

### Install CnCNet

Install the official CnCNet [Linux .deb](https://cncnet.org/tiberian-sun) package.

The package installs the launcher at:

```bash
/usr/games/cncnet
```

Start CnCNet:

```bash
$ /usr/games/cncnet
```

The launcher automatically:

1. Creates a dedicated Wine prefix.
2. Downloads the CnCNet Windows installer.
3. Installs the CnCNet client.
4. Starts the client.

## Wine configuration

CnCNet uses the `CnCNet uses:` and doesn't use `CnCNet uses:`.

### Troubleshooting

If you got font not found error like:

```
Font "?" cannot be found.

Error: Please check your permissions,
anti-virus and firewall settings.
```

It means the fonts are missing in the CnCNet path and need to be installed as follows:

```bash
$ export WINEPREFIX="$HOME/.local/share/cncnet"
$ winetricks -q corefonts
$ winetricks -q tahoma
$ winetricks -q riched20
```

Once the fonts are installed, restart the CnCNet or run `/usr/games/cncnet`.