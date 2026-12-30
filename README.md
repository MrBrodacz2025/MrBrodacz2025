<div align="center">

# MrBrodacz2025

**Software & UI design — native desktop tools, Minecraft infrastructure, iOS apps.**

No framework where a binary is enough. No number on screen that the machine did not actually report.

![Linux](https://img.shields.io/badge/Linux-Fedora%2045%20%C2%B7%20KDE%20Plasma%206-3C3F41?logo=linux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11-0078D6?logo=windows&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-SwiftUI-1C1C1E?logo=apple&logoColor=white)
![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-6%20%C2%B7%20Kirigami%206-41cd52?logo=qt&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white)

**English** · [Polski](#polski)

</div>

---

## English

I build the tools I actually use, and I ship them for the platform they belong on. A system monitor is a Qt 6
binary, not a Chromium window. A launcher is a licensed Minecraft client wrapper with real modpack handling, not a
script that guesses. When a sensor is unreadable, my UI prints `—` and the reason instead of inventing a plausible
value.

### 🔭 Featured

#### [MrBrodacz Task Manager](https://github.com/MrBrodacz2025/mrbrodacz-taskmanager)
**Native Linux task & system manager — C++20, Qt 6 QML, Kirigami 6.**

![license](https://img.shields.io/badge/license-GPL--3.0--or--later-orange)
![release](https://img.shields.io/github/v/release/MrBrodacz2025/mrbrodacz-taskmanager?label=release)
![build](https://img.shields.io/github/actions/workflow/status/MrBrodacz2025/mrbrodacz-taskmanager/build.yml?label=build)
![languages](https://img.shields.io/badge/QML%20%C2%B7%20C%2B%2B-54%25%20%2F%2044%25-blue)

- **21 pages, 47 QML components** in five sections: Overview, Performance, Hardware, Gaming & media, System.
- Every reading comes from `/proc`, `/sys`, NVML, D-Bus or `journalctl` — **never a fabricated estimate**.
- A release is a **~7 MB binary** with live charts, not a 200 MB Electron bundle; sampling runs on a dedicated
  `mtm-sampler` worker thread and history lives in ring buffers.
- Ships as **RPM, DEB, AppImage and source tarball** with `SHA256SUMS`; every artifact is installed in a clean
  container and all 21 pages are instantiated headless before publication — the AppImage is also run on a Fedora
  with **zero Qt or KDE packages installed**.
- **Never runs as root** — privileged work goes through systemd and polkit. Killing, renicing and affinity changes
  only apply to your own processes.
- Tested on Fedora 45 + Plasma 6 + Qt 6.12; CI covers Fedora, Debian 13 and Ubuntu 26.04; two QTest suites under
  `ctest`; a platform seam in `src/platform/` is already preparing a Windows port.
- 1026 `qsTr()` call sites, complete EN + PL catalogs.

#### [EnderGate](https://github.com/MrBrodacz2025/Minecraft-Launcher)
**Unofficial Minecraft Java Edition launcher — Electron 40, TypeScript, React 18, Tailwind.**

![license](https://img.shields.io/badge/license-GPL--3.0--only-blue)
![release](https://img.shields.io/github/v/release/MrBrodacz2025/Minecraft-Launcher?label=release)
![stars](https://img.shields.io/github/stars/MrBrodacz2025/Minecraft-Launcher?label=stars)

- Minecraft **1.17.2 and up**, automatic **Fabric / Forge / NeoForge** detection.
- **CurseForge and Modrinth** browsing, search and one-click modpack install with hash verification, plus
  per-modpack update checking (CurseForge feeds the auto-update path today).
- Discord Rich Presence, Java runtime management, secure credential storage, theming with a custom accent colour,
  Polish and English UI.
- Published downloads are **Linux AppImage and tar.gz** — Windows and macOS artifacts are produced by CI but not
  attached to the release yet.

#### [G.L.A.D.O.S System Panel](https://github.com/MrBrodacz2025/G.L.A.D.O.S---Experimental)
**Portal 2-inspired autonomous Linux admin panel — Flask + vanilla JS, GPL-3.0.**

![version](https://img.shields.io/badge/version-6.1.x-00e5ff)
![python](https://img.shields.io/badge/Flask-3-3776AB?logo=flask&logoColor=white)

- Live CPU / RAM / disk / network / temperature dashboard with 60-point history, process manager, alerting.
- Four personality cores (ATLAS, RICK, FACT, RAGE), a "consciousness" layer, sarcasm included.
- Polish text-to-speech run through a Web Audio **vocoder** for the Aperture Science voice, plus voice input.
- ~2000-line Flask backend, 15 routes, PL/EN i18n, automatic version bumping. Labelled **experimental** on purpose.

### 📦 Also here

| Repository | What it is | Status |
|---|---|---|
| [start-PC-from-Iphone-app](https://github.com/MrBrodacz2025/start-PC-from-Iphone-app) | Wake-on-LAN iOS app + a Windows Flask agent for token-authenticated shutdown and live CPU/GPU temperatures | works, CI-built unsigned `.ipa` |
| [ESP8266-Minecraft-server-logs](https://github.com/MrBrodacz2025/ESP8266-Minecraft-server-logs) | Streams the latest commands of a Minecraft Java server to a NodeMCU ESP8266 + SSD1306 display | done — built with [UNITRONIX](https://github.com/UNITRONIX) |
| [bio](https://github.com/MrBrodacz2025/bio) | Short self-introduction kept as a repository description | — |
| [AtlasOS-BetterManager](https://github.com/MrBrodacz2025/AtlasOS-BetterManager) | Fork of [Atlas-OS/Atlas](https://github.com/Atlas-OS/Atlas) kept as a Windows-optimisation reference (no custom commits) | upstream mirror |

### 🛠 How I work

- **Data honesty over polish.** A missing sensor is reported as unavailable with its reason.
- **Native first.** Qt 6 and Kirigami for Linux desktop work; Electron only where a browser runtime genuinely pays
  for itself, like a Minecraft launcher.
- **Reproducible packaging.** Real distro artifacts with checksums, built in CI and smoke-tested before release.
- **Nothing risky as root.** Privileged actions are delegated to polkit so the user sees what is being approved.
- **Bilingual by default.** Polish and English UI strings in the apps I actually ship.

### 🌐 Elsewhere

[**mrbrodacz.com.pl**](https://mrbrodacz.com.pl) — MrBrodacz Team portal: free Minecraft server hosting with a
panel, Minecraft tools and my own browser games ·
[About me](https://mrbrodacz.com.pl/bio) ·
[YouTube](https://www.youtube.com/@Mr_Brodacz)

---

## Polski

![język](https://img.shields.io/badge/j%C4%99zyk-polski-DC143C)

Buduję narzędzia, których sam używam na co dzień, i wydaję je tam, gdzie powinny działać. Menedżer systemu to
natywny plik binarny Qt 6, a nie okno Chromium. Launcher to porządna nakładka na legalnego klienta Minecraft, a nie
skrypt, który wszystko zgaduje. Gdy czujnika nie da się odczytać, aplikacja pokazuje `—` wraz z powodem, zamiast
podstawiać wiarygodnie wyglądającą liczbę.

### 🔭 Wyróżnione projekty

#### [MrBrodacz Task Manager](https://github.com/MrBrodacz2025/mrbrodacz-taskmanager)
**Natywny linuksowy menedżer zadań i systemu — C++20, Qt 6 QML, Kirigami 6.**

![licencja](https://img.shields.io/badge/licencja-GPL--3.0--lub%20nowsz%C4%99-orange)

- **21 stron i 47 komponentów QML** w pięciu sekcjach: Przegląd, Wydajność, Sprzęt, Gaming i media, System.
- Wszystkie dane z `/proc`, `/sys`, NVML, D-Bus i `journalctl` — **bez zmyślonych wartości**.
- Wydanie to plik binarny wielkości **~7 MB** z żywymi wykresami, a nie 200 MB paczka z Electronem; próbkowanie
  działa na osobnym wątku `mtm-sampler`, historia trafia do buforów pierścieniowych.
- Formaty **RPM, DEB, AppImage i tarball źródłowy** z `SHA256SUMS`; każdy artefakt jest instalowany w czystym
  kontenerze, a wszystkie 21 stron tworzonych headless przed publikacją. AppImage jest dodatkowo testowany na
  Fedorze **bez żadnych pakietów Qt ani KDE**.
- **Nigdy jako root** — operacje uprzywilejowane idą przez systemd i polkit; zabijanie, zmiana priorytetu i
  przypisanie do rdzeni dotyczą tylko Twoich procesów.
- Testowane na Fedora 45 + Plasma 6 + Qt 6.12; CI ogarnia Fedorę, Debiana 13 i Ubuntu 26.04; dwa zestawy QTest pod
  `ctest`; warstwa `src/platform/` przygotowuje przeniesienie na Windows.
- 1026 wywołań `qsTr()`, kompletne katalogi PL i EN.

#### [EnderGate](https://github.com/MrBrodacz2025/Minecraft-Launcher)
**Nieoficjalny launcher Minecraft Java Edition — Electron 40, TypeScript, React 18, Tailwind.**

- Minecraft od **1.17.2**, automatyczna detekcja **Fabric / Forge / NeoForge**.
- Przeglądanie **CurseForge i Modrinth**, instalacja modpacków jednym kliknięciem z weryfikacją hashy oraz
  sprawdzanie aktualizacji modpacku (ścieżka auto-aktualizacji opiera się dziś na CurseForge).
- Discord Rich Presence, zarządzanie Javą, bezpieczne przechowywanie kredensów, motyw z własnym kolorem akcentu,
  interfejs polski i angielski.
- Pliki wydania to **AppImage i tar.gz na Linuksa** — CI buduje też wersje Windows i macOS, ale nie są jeszcze
  dołączone do release'u.

#### [G.L.A.D.O.S System Panel](https://github.com/MrBrodacz2025/G.L.A.D.O.S---Experimental)
**Panel administracyjny Linuxa inspirowany Portal 2 — Flask + czysty JS, GPL-3.0.**

- Dashboard CPU / RAM / dysku / sieci / temperatur z 60-punktową historią, menedżer procesów i alerty.
- Cztery rdzenie osobowości (ATLAS, RICK, FACT, RAGE) i warstwa „świadomości”.
- Polski TTS przepuszczony przez **wokoder** w Web Audio API dla głosu z Aperture Science, plus rozpoznawanie mowy.
- Backend Flask (~2000 linii), 15 tras, i18n PL/EN, automatyczne podbijanie wersji. **Status: eksperymentalny.**

### 📦 Pozostałe repozytoria

| Repozytorium | Co to jest | Status |
|---|---|---|
| [start-PC-from-Iphone-app](https://github.com/MrBrodacz2025/start-PC-from-Iphone-app) | Aplikacja iOS (Wake-on-LAN) + serwer Flask na Windows z wyłączaniem po tokenie i odczytem temperatur | działa, CI buduje niepodpisany `.ipa` |
| [ESP8266-Minecraft-server-logs](https://github.com/MrBrodacz2025/ESP8266-Minecraft-server-logs) | Przekazuje najnowsze komendy z serwera Minecraft Java na NodeMCU ESP8266 i wyświetlacz SSD1306 | gotowe — we współpracy z [UNITRONIX](https://github.com/UNITRONIX) |
| [bio](https://github.com/MrBrodacz2025/bio) | Krótki opis siebie trzymany w opisie repozytorium | — |
| [AtlasOS-BetterManager](https://github.com/MrBrodacz2025/AtlasOS-BetterManager) | Fork [Atlas-OS/Atlas](https://github.com/Atlas-OS/Atlas) jako odniesienie dla optymalizacji Windows (bez własnych commitów) | lustro upstreamu |

### 🛠 Jak pracuję

- **Uczciwość danych ponad wykończenie.** Brak odczytu jest komunikowany wraz z przyczyną.
- **Natywnie, gdzie się da.** Qt 6 i Kirigami na desktopie Linuksa; Electron tylko tam, gdzie runtime przeglądarki
  naprawdę się zwraca.
- **Powtarzalne wydania.** Prawdziwe paczki dystrybucyjne z sumami kontrolnymi, budowane w CI i testowane przed
  publikacją.
- **Bez roota.** Uprawnienia podnoszone przez polkit, żebyś widział, na co się zgadzasz.
- **Dwujęzyczność domyślna.** Polskie i angielskie napisy w aplikacjach, które faktycznie wydaję.

### 🌐 Znajdziesz mnie

[**mrbrodacz.com.pl**](https://mrbrodacz.com.pl) — portal MrBrodacz Team: darmowy hosting serwerów Minecraft
z panelem, narzędzia Minecraft i moje własne gry przeglądarkowe ·
[O mnie](https://mrbrodacz.com.pl/bio) ·
[YouTube](https://www.youtube.com/@Mr_Brodacz)

---

<div align="center">

9 publicznych repozytoriów · ~57 własnych commitów · na co dzień Fedora 45 + KDE Plasma 6

</div>
