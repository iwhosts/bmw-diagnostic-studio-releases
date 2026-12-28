<div align="center">

# BMW Diagnostic Studio

**Független, modern diagnosztikai alkalmazás BMW E-szériás járművekhez.**

[![Windows x64](https://img.shields.io/badge/Windows-11%20x64-2476C5?style=flat-square&logo=windows&logoColor=white)](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases)
![Read only](https://img.shields.io/badge/Diagnosztika-csak%20olvas%C3%A1s-1F9D78?style=flat-square)
![Development](https://img.shields.io/badge/%C3%81llapot-k%C3%ADs%C3%A9rleti-F0A356?style=flat-square)
[![Latest release](https://img.shields.io/github/v/release/iwhosts/bmw-diagnostic-studio-releases?label=Release&style=flat-square&color=407ACF)](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases)

**Magyar** · [English](README.en.md)

[**↓ Windows-kliens letöltése**](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases/latest/download/BMWDiagnosticStudio-client.zip) · [Kiadások](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases) · [Telepítés](#telepítés) · [Funkciók](#funkciók) · [Segítség](#segítség)

</div>

![BMW Diagnostic Studio – E83 hálózati busztérkép, szimulációs üzemmód](assets/bus-map.png)

*Valódi programképernyő a 0.2.0 fejlesztői verzióból, szimulált járművel.*

## Mi a BMW Diagnostic Studio?

A BMW Diagnostic Studio egy fejlesztés alatt álló, önálló diagnosztikai alkalmazás, melynek célja egy átlátható, könnyen kezelhető E-szériás BMW diagnosztikai környezet kialakítása. Az első kutatási profil a **BMW X3 E83 3.0d (160 kW / 218 LE)**.

A program **nem igényel telepített INPA-t, ISTA-t, EDIABAS-t vagy gyári BMW adatfájlokat**. Saját kommunikációs motorral és bővíthető ECU-definíciókkal készül.

> [!IMPORTANT]
> Ez kísérleti, olvasási célú előzetes kiadás, nem kész szervizdiagnosztikai termék. A valódi autós kommunikáció még nincs teljes körűen validálva. A szimulátor autó és kábel nélkül is használható.

## Telepítés

### 1. Letöltés

Nyisd meg a [Releases / Kiadások](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases) oldalt, és válaszd ki a legújabb közzétett stabil kiadást.

Az **Assets** részből ezt a fájlt töltsd le (vagy használd a fenti közvetlen letöltési linket):

`BMWDiagnosticStudio-client.zip`

Ez a teljes Windows-klienscsomag. Az `app.zip` és a `manifest.json` fájlok a frissítőhöz készültek; új felhasználóként nem kell külön letöltened őket. A GitHub automatikus *Source code* ZIP-je sem telepítő.

Az első Windows-csomag (0.2.0) fordítása, tesztelése, aláírása és publikálása sikeres volt. A valódi autós és a végponttól végpontig tartó frissítési teszt még folyamatban van.

### 2. Kicsomagolás

Csomagold ki a teljes ZIP-fájlt egy írható mappába. Például:

```text
%LOCALAPPDATA%\BMWDiagnosticStudio
```

Ne futtasd közvetlenül a ZIP-ből, és ne mozgass külön fájlokat a csomag mappái közül.

### 3. Indítás

A kicsomagolt mappában indítsd el a **start.bat** fájlt. Ez elindítja a grafikus frissítőt és a diagnosztikai alkalmazást.

A kiadott Windows-klienshez nem szükséges külön Python, GitHub-fiók vagy aláírókulcs. A jelenlegi csomag hordozható ZIP, nem telepítővarázsló.

> [!NOTE]
> A frissítőkiadások digitálisan aláírtak, de ez nem azonos a Microsoft Authenticode EXE-aláírással. A Windows jelezhet ismeretlen kiadót. Csak az innen származó csomagot használd, és ne kapcsold ki a Windows védelmét.

### 4. Első használat

Próbáld ki először a **Szimulátor indítása** lehetőséget. A program egy virtuális E83-at azonosít, majd megnyitja a járműspecifikus menüket.

![Azonosítási képernyő – interfészkeresés és szimulátor](assets/identification.png)

Valódi autós kutatási teszthez:

1. Álló járműnél, leállított motor mellett csatlakoztasd a kompatibilis K-Line módú FTDI K+DCAN interfészt.
2. Kapcsold be a gyújtást, és zárj be minden más diagnosztikai programot.
3. Ellenőrizd a kiválasztott COM-portot és a kísérleti diagnosztikai módot.
4. Indítsd el a járműtesztet. Sikeres, egyértelmű VIN-azonosítás esetén megjelennek a támogatott jármű menüi.

A sikertelen olvasás nem jelenti automatikusan, hogy az ECU hibás. A tesztet ne használd vezetés közben.

## Funkciók

| Funkció | Jelenlegi állapot |
| :--- | :--- |
| Modern, sötét grafikus felület, ikonok és járműspecifikus menük | Elérhető |
| FTDI interfészkeresés és kézi COM-port kiválasztás | Elérhető |
| Helyi VIN-dekódolás – támogatott E83 típuskódok | Elérhető |
| VIN-kiolvasás és ECU-felderítés valós járművön | Kísérleti |
| DS2 / KWP közvetlen K-Line kommunikáció | Kísérleti |
| Grafikus PT-CAN / K-Bus / D-Bus hálózati térkép | Dokumentációalapú E83 térkép |
| ECU-válaszállapotok és nyers HEX adatok | Elérhető / kísérleti hardvermód |
| Virtuális jármű és ECU-szimulátor | Elérhető |
| Élőadat-grafikonok és CSV export | Csak szimulált adatok |
| JSONL kommunikációs napló, offline keret-ellenőrzés | Elérhető |
| Aláírt frissítések, felhasználói jóváhagyással | Az aláírt Windows-kiadás publikálva; végponttól végpontig tesztelés még szükséges |

A térkép az E83 család dokumentált hálózatát ábrázolja, nem egy konkrét autó fizikailag bemért kábelezését. Egy ECU pozitív válasza nem igazolja annak pontos variánsát, hibamentességét vagy buszkapcsolatát.

## Programképek

| Vezérlőegységek | Élő adatok |
| :---: | :---: |
| [![ECU-lista és HEX adatok](assets/ecu-list.png)](assets/ecu-list.png) | [![Szimulált motorélőadatok](assets/live-data.png)](assets/live-data.png) |
| Kattintható ECU-lista, válaszállapot, protokoll és részletek. | Fordulatszám, rail nyomás, töltőnyomás és hűtőfolyadék-hőmérséklet grafikonjai. |

*A képernyőkép-adatok szimuláltak. Nem valós autóból kiolvasott mérési eredmények.*

## Rendszerkövetelmények

| | |
| :--- | :--- |
| Operációs rendszer | Windows 11, x64 |
| Telepítési mód | Teljes ZIP kicsomagolása; felhasználói írható mappa |
| Diagnosztikai interfész | Kompatibilis FTDI K+DCAN kábel K-Line módban; külön illesztőprogram szükséges lehet |
| Internet | Letöltéshez és frissítésekhez; szimulációhoz nem szükséges |
| Jármű | Első kutatási profil: BMW E83 X3 3.0d |

**Jelenleg nem támogatott:** D-CAN, ICOM, ENET, kódolás, flash, hibakódtörlés, aktuátorteszt és valódi élőadatok. Más E-szériás típusok későbbi kutatási célok; nem jelentenek jelenlegi kompatibilitást.

## Automatikus frissítések

A frissítő indításkor, majd futás közben ötpercenként keresi az új stabil kiadásokat. Az új verzió letöltését neked kell jóváhagynod.

A rendszer a kiadás digitális aláírását és a csomag SHA-256 integritását ellenőrzi. Az új alkalmazás külön verziómappába kerül, és csak a futó diagnosztikai program normál bezárása után aktiválódik. Az előző verzió megmarad, korai indítási hiba esetén visszaállítás kísérelhető meg. A frissítő nem kényszeríti leállásra a járműtesztet.

## Segítség

Ha hibát találsz vagy a program nem ismeri fel az interfészt, jelezd a [GitHub Issues](https://github.com/iwhosts/bmw-diagnostic-studio-releases/issues) felületen.

Hasznos adatok:

- Programverzió és Windows-verzió.
- Interfész típusa, COM-port és választott protokoll.
- A hiba rövid leírása; ha szükséges, anonimizált naplórészlet.

**Ne tegyél nyilvánossá teljes VIN-t, személyes adatot, licenckulcsot, GitHub-tokent vagy más bizalmas adatot.**

---

<div align="center">

[**↓ Windows-kliens letöltése**](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases/latest/download/BMWDiagnosticStudio-client.zip) · [English version](README.en.md)

Független fejlesztés · Nem a BMW AG hivatalos terméke vagy márkaszervizi rendszere.  
A BMW megnevezés a kompatibilitás céljának azonosítására szolgál.

</div>
