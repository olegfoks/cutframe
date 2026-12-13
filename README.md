# Cut+Frame

CNC filingų (fasadų frezavimo) programa: šablonai, frezų katalogas, 3D peržiūra, išdėstymas lakštuose, G-kodas.

Šioje saugykloje – tik atnaujinimų kanalas:

- `version.json` – naujausios versijos aprašas. Programa jį skaito iš
  `https://raw.githubusercontent.com/olegfoks/cutframe/main/version.json`.
- `CutFrame.exe` – naujausia programa (atsisiunčiama tiesiogiai, kaip Cut+Drill).

## Naujos versijos išleidimas

1. `start.py` → `APP_VERSION`, sukompiliuoti `build_exe.bat` → `dist\CutFrame.exe`.
2. Įkelti `CutFrame.exe` čia (šakoje `main`) ir atnaujinti `version.json` (versija, SHA-256, aprašymas):
   `python tools\make_release.py dist\CutFrame.exe 0.872 https://raw.githubusercontent.com/olegfoks/cutframe/main/CutFrame.exe "Kas naujo"`

`version.json` ir `.exe` SHA-256 turi sutapti, kitaip programa atnaujinimo neįdiegs.
