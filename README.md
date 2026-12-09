# dxstation-updates
Updates van DX Station voor Yaesu (bèta). Het programma haalt ze zelf op.

**Downloaden:** [nieuwste versie](https://github.com/pd0in/dxstation-updates/releases/latest) (onderaan bij Assets).

- **Windows:** `DX-Station-Setup-Windows-<versie>.exe`
- **Mac:** `DX-Station-Mac-<versie>.zip`
- **Linux (64-bit pc):** `DX-Station-Linux-<versie>.AppImage`, zie hieronder

## Linux installeren

Dit is de eerste Linux-versie en hij is nog niet op een echte Linux-computer getest. Werkt iets niet, mail dan het logbestand (Help › Logbestand tonen) en wat de terminal laat zien.

1. Zet het `.AppImage`-bestand in een vaste map (het programma werkt zichzelf later bij door dit bestand te vervangen).
2. Maak het uitvoerbaar: rechtermuisknop › Eigenschappen › Rechten › "Uitvoeren als programma toestaan", of in een terminal:
   ```
   chmod +x DX-Station-Linux-*.AppImage
   ```
3. Geef jezelf eenmalig toegang tot de USB-poort van je set, en log daarna uit en weer in:
   ```
   sudo usermod -aG dialout $USER
   ```
   (Arch/Manjaro: groep `uucp` in plaats van `dialout`.)
4. Dubbelklik op het bestand om te starten.

Start hij niet en zie je iets over FUSE of `libfuse.so.2`? Installeer dan eenmalig libfuse2:
- Ubuntu 24.04 en nieuwer, Mint 22: `sudo apt install libfuse2t64`
- Ubuntu 22.04, Mint 21, Debian: `sudo apt install libfuse2`
- Fedora: `sudo dnf install fuse-libs`

Nog niet in de Linux-versie: de bandscoop van de FT-710 en SDRplay.
