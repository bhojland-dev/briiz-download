<p align="center"><img src="docs/icon.png" width="120" alt="Briiz"></p>

<h1 align="center">Briiz</h1>

<p align="center">En monofonisk synthesizer i analog stil til Mac, som AU, VST3 og som selvstændig app.</p>

<p align="center"><a href="https://github.com/bhojland-dev/briiz-download/releases/latest/download/Briiz-Installer.pkg"><b>⬇&nbsp;&nbsp;Hent Briiz til Mac</b></a></p>

<p align="center"><img src="docs/briiz.png" alt="Briiz"></p>

Virker på macOS 11 eller nyere, både på Apple Silicon og Intel. [Tidligere versioner](https://github.com/bhojland-dev/briiz-download/releases).

## Sådan installerer du

1. Klik på **Hent Briiz til Mac** ovenfor og dobbeltklik på den hentede **Briiz-Installer.pkg**.
2. Første gang siger macOS, at den ikke kan bekræfte, at filen er fri for skadelig software, fordi Briiz
   ikke er signeret af Apple. Tryk **OK** eller **Udført** (ikke "Flyt til papirkurv"), og gør så følgende:
   - Åbn **Systemindstillinger → Anonymitet & sikkerhed**
   - Rul ned til beskeden om "Briiz-Installer.pkg" og tryk **Åbn alligevel**
   - Skriv din adgangskode
3. Følg installeren: **Fortsæt → Installer**. Under *Tilpas* kan du fravælge AU, VST3 eller appen.
4. Genstart dit musikprogram og find **Briiz** blandt dine instrumenter.

| Del | Til | Placering |
|---|---|---|
| Audio Unit | Logic Pro, GarageBand, MainStage | `/Library/Audio/Plug-Ins/Components/Briiz.component` |
| VST3 | Ableton Live, Bitwig, Cubase, Reaper m.fl. | `/Library/Audio/Plug-Ins/VST3/Briiz.vst3` |
| App | Spil uden musikprogram | `/Programmer/Briiz.app` |

**Logic Pro finder den ikke?** Åbn *Logic Pro → Indstillinger → Plug-in-manager* og tryk *Nulstil og scan igen*.

**Afinstallér:** slet de tre filer ovenfor.

---

## English

Briiz is a monophonic analog-style synthesizer for Mac (AU, VST3 and standalone app), macOS 11 or later,
Apple Silicon and Intel.

1. Click **Hent Briiz til Mac** above and double-click the downloaded **Briiz-Installer.pkg**.
2. Briiz is not signed by Apple, so macOS blocks it the first time. Click **Done** (not "Move to Bin"),
   open **System Settings → Privacy & Security** and click **Open Anyway**.
3. Click **Continue → Install** and restart your music app.

Files go to `/Library/Audio/Plug-Ins/Components`, `/Library/Audio/Plug-Ins/VST3` and `/Applications`.
To uninstall, delete them.
