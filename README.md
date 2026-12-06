# Cut+Frame

CNC filingų (fasadų frezavimo) programa: šablonai, frezų katalogas, 3D peržiūra, išdėstymas lakštuose, G-kodas.

Šioje saugykloje – tik atnaujinimų kanalas:

- `version.json` – naujausios versijos aprašas. Programa jį skaito iš
  `https://raw.githubusercontent.com/olegfoks/cutframe/main/version.json`.
- `CutFrame.exe` – prie kiekvienos versijos skilties **Releases** (pvz. `v0.86`).

## Naujos versijos išleidimas

1. `start.py` → `APP_VERSION = "0.86"`, sukompiliuoti `build_exe.bat` → `dist\CutFrame.exe`.
2. Releases → nauja versija `v0.86` → prisegti `CutFrame.exe`.
3. `python tools\make_release.py dist\CutFrame.exe 0.86 https://github.com/olegfoks/cutframe/releases/download/v0.86/CutFrame.exe "Kas naujo"`
4. Gautą `version.json` įkelti čia (šakoje `main`).

`version.json` ir `.exe` SHA-256 turi sutapti, kitaip programa atnaujinimo neįdiegs.
