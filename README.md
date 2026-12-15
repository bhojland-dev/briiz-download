<p align="center"><img src="docs/icon.png" width="120" alt="Briiz"></p>

<h1 align="center">Briiz</h1>

<p align="center">A monophonic analog-style synthesizer for Mac, as AU, VST3 and a standalone app.</p>

<p align="center"><a href="https://github.com/bhojland-dev/briiz-download/releases/latest/download/Briiz-Installer.pkg"><b>⬇&nbsp;&nbsp;Download Briiz for Mac</b></a></p>

<p align="center"><a href="https://github.com/bhojland-dev/briiz-download/raw/main/docs/briiz-demo.mp4">🔊&nbsp;&nbsp;Listen to Briiz</a><br><sub>A 31-second video of all 10 presets (MP4, 1.8 MB). It downloads, then plays when you open it.</sub></p>

<p align="center"><img src="docs/briiz.png" alt="Briiz"></p>

Runs on macOS 11 or later, on both Apple Silicon and Intel Macs. [Earlier versions](https://github.com/bhojland-dev/briiz-download/releases).

## How to install

1. Click **Download Briiz for Mac** above and double-click the downloaded **Briiz-Installer.pkg**.
2. The first time, macOS says it cannot verify that the file is free of malware, because Briiz
   is not signed by Apple. Click **Done** (not "Move to Bin"), and then:
   - Open **System Settings → Privacy & Security**
   - Scroll down to the message about "Briiz-Installer.pkg" and click **Open Anyway**
   - Enter your password
3. Follow the installer: **Continue → Install**. Under *Customize* you can leave out the AU, the VST3 or the app.
4. Restart your music app and find **Briiz** among your instruments.

| Part | For | Location |
|---|---|---|
| Audio Unit | GarageBand, Logic Pro, MainStage | `/Library/Audio/Plug-Ins/Components/Briiz.component` |
| VST3 | Ableton Live, Bitwig, Cubase, Reaper and others | `/Library/Audio/Plug-Ins/VST3/Briiz.vst3` |
| App | Play without a music app | `/Applications/Briiz.app` |

**Updating?** Install the new version the same way. Quit your music app completely first (**⌘Q**) and open it again afterwards, so it loads the new version.

**Logic Pro doesn't find it?** Open *Logic Pro → Settings → Plug-in Manager* and click *Reset & Rescan Selection*.

**Your own presets:** click the preset name in Briiz and choose **Save As…**. Your presets are listed under **User** in the same menu, where you can also rename and delete them. They are saved in `~/Library/Audio/Presets/Briiz` (in Finder: **Go → Go to Folder…**). Copy that folder to keep them or to move them to another Mac.

**Uninstall:** delete the three files above.
