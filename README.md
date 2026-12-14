# arch-pkgbuilds

Personal Arch Linux `PKGBUILD` repository automatically built with GitHub Actions and published to GitHub Pages.

## Available Packages

- `brother-mfc-b7810dw` — LPR and CUPS driver for the Brother MFC-B7810DW printer (4.1.1)

## `pacman` / `yay` / `paru` Configuration

Add the following section to `/etc/pacman.conf`:

```ini
[memus]
SigLevel = Optional TrustAll
Server = https://memus.github.io/arch-pkgbuilds/$arch
```

Then refresh the package database and install the package:

```bash
sudo pacman -Sy brother-mfc-b7810dw
```

From then on, `pacman`, `yay`, and `paru` will automatically find and update packages from this repository.
