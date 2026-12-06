# StageControl — pirmasis MVP

StageControl yra Windows programa, jungianti vietinių garso failų atkūrimą ir Microsoft PowerPoint demonstracijos valdymą.

## Reikalavimai

- Windows 10 arba Windows 11
- Python 3.10+ (rekomenduojama Python 3.11 arba 3.12)
- Įdiegtas Microsoft PowerPoint (desktop versija)
- Projektorius / antras ekranas (kai norima rodyti skaidres atskirai)

## Paleidimas

1. Išarchyvuokite aplanką.
2. Dukart spustelėkite `install.bat`.
3. Kai diegimas baigsis, paleiskite `run.bat`.

Arba terminale:

```powershell
py -3 -m pip install -r requirements.txt
py -3 main.py
```

## Kaip naudoti

### Muzika
- `+ ADD TRACKS` — įkelti MP3, WAV ir kitus palaikomus garso failus.
- Dukart spustelėkite dainą sąraše arba pažymėkite ją ir spauskite PLAY.
- Nutempkite dainą iš grojaraščio ant norimos iš 8 greito paleidimo plytelių. Taip pat galima naudoti `ASSIGN SELECTED TO QUICK LAUNCH`.
- Grojaraštis ir greitojo paleidimo priskyrimai išsaugomi `stagecontrol_settings.json`.

### PowerPoint
- Prijunkite projektorių / antrą ekraną prieš paleisdami skaidrių demonstraciją.
- Spauskite `OPEN POWERPOINT FILE`, pasirinkite `.pptx` arba `.ppt`.
- Pasirinkite ekraną ir spauskite `START SHOW`.
- Skaidres valdykite Next / Previous / Go to Slide mygtukais.
- `BLACKOUT` laikinai užtemdo demonstraciją; paspaudus dar kartą, skaidrės grąžinamos. Jei PowerPoint atmeta komandą (pvz., demonstracija jau uždaryta), programa parodys aiškesnį pranešimą.
- Po skaidrių numeriu rodomos dabartinės ir kitos skaidrės miniatiūros (PowerPoint eksportuoja jų peržiūras į laikiną Windows aplanką).
- Ekranų sąrašas sudaromas pagal prijungtus Windows ekranus; pasirinkimas perduodamas PowerPoint kaip 1-based `ShowOn` numeris.
- `END SHOW` uždaro demonstracijos režimą, bet ne pačią PowerPoint programą.

## Klaviatūros trumpiniai

- Ctrl + Alt + P — Play / Pause
- Ctrl + Alt + S — Stop
- Ctrl + Alt + Right — kita daina
- Ctrl + Alt + Left — ankstesnė daina
- Ctrl + Alt + Up — kita skaidrė
- Ctrl + Alt + Down — ankstesnė skaidrė
- Ctrl + Alt + B — Blackout / Restore

Trumpiniai veikia, kai StageControl programa aktyvi arba jos langas yra atidarytas Windows programų sesijoje. Tai nėra globalūs Windows hotkey, kurie veiktų visose programose.

## Svarbu — pirmojo prototipo ribos

- Tai veikiantis pradinis prototipas, o ne galutinai ištestuota renginių produkcinė versija. Blackout ir ekranų pasirinkimas turi būti patikrinti konkrečiame Windows / Office / projektoriaus derinyje.
- Garso formatų palaikymas priklauso nuo Windows / Qt Multimedia kodekų.
- PowerPoint automatizavimui būtina įdiegta Microsoft PowerPoint desktop programa ir `pywin32`.
- Monitorių numeracija PowerPoint aplinkoje gali skirtis nuo Windows ekrano numeracijos. Pirmą kartą būtina patikrinti projektoriaus pasirinkimą.
- Kol kas nėra automatinio atkūrimo po programos ar kompiuterio gedimo, garso crossfade, cue taškų, MIDI / Stream Deck palaikymo ar globalių klavišų.
- Prieš naudojant gyvame renginyje, išbandykite su tikru projektoriumi ir visais naudojamais garso failais.

## Tolimesnis vystymas

1. Tiksliai suderinti PowerPoint projektoriaus ekrano parinkimą.
2. Padaryti greito paleidimo plytelių pavadinimų / spalvų redagavimą.
3. Pridėti kelis atskirus grojaraščius ir renginio profilius.
4. Pridėti globalius klaviatūros trumpinius.
5. Supakuoti į vieną Windows `.exe` diegiamą programą.
