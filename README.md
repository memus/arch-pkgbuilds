# arch-pkgbuilds

Prywatne repozytorium paczek Arch Linux (`PKGBUILD`) budowane automatycznie przez GitHub Actions i publikowane na GitHub Pages.

## Dostępne pakiety

- `brother-mfc-b7810dw` — sterownik LPR i CUPS dla drukarki Brother MFC-B7810DW (4.1.1)

## Konfiguracja `pacman` / `yay` / `paru`

Dodaj poniższą sekcję do `/etc/pacman.conf`:

```ini
[memus]
SigLevel = Optional TrustAll
Server = https://memus.github.io/arch-pkgbuilds/$arch
```

Następnie odśwież bazę i zainstaluj pakiet:

```bash
sudo pacman -Sy brother-mfc-b7810dw
```

Od tego momentu `pacman`, `yay` oraz `paru` będą automatycznie widzieć i aktualizować pakiety z tego repozytorium.
