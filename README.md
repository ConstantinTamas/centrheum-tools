# Centrheum desktop app

**Version 1.1** (6 December 2026): JADAS and LoSCAT modules.

The JADAS module is first used in the clinic on 7 December 2026. The LoSCAT module has been checked with fictitious data only and has not yet been used in the clinic.

## What it is

A local desktop app for paediatric rheumatology clinics that runs without an internet connection. It contains two modules:

- **JADAS:** a disease activity calculator for juvenile idiopathic arthritis (JIA): it gives the cJADAS-10, the JADAS-10 and the JADAS-71, and classifies the disease activity state by the 2021 ACR cutoffs.
- **LoSCAT:** patient log and follow-up in localised scleroderma: it records the 18 × 6 regional scores and the physician global assessments (PGA), calculates the mLoSSI, the LoSDI and the activity state (LoSCAT scoring v1.5), and shows a timeline, a regional heat map, treatments and screening reminders.

The app's interface is currently in Hungarian; the LoSCAT module also has an English language switch.

The web versions, which store no data, are available in English and Hungarian on Centrheum:

- English: [JADAS calculator](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/), [User guide](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/user-guide/), [Background and reliability](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/background/); [LoSCAT](https://www.centrheum.com/healthcare-professionals/tools/loscat/)
- Hungarian: [JADAS-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/), [Használati útmutató](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/utmutato/), [Háttér és megbízhatóság](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/hatter/); [LoSCAT](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/loscat/)

## Download

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip (172 kB)

SHA-256: `fc30b90306b0ef290b17e932d0af433d85d7422263931791157ec28a0ee2c10b`

After downloading, check that the command below prints this value:

- Mac (Terminal): `shasum -a 256 Centrheum-asztali.zip`
- Windows (Command Prompt): `certutil -hashfile Centrheum-asztali.zip SHA256`

Unzipped, it gives the `Centrheum-asztali` folder.

## Requirements

Python 3.9 or later from [python.org](https://www.python.org/downloads/). On Windows, tick “Add python.exe to PATH” during installation. No external Python packages and no internet connection are needed.

## Starting the app

Unzip the file into a local folder that is not synchronised with a cloud service, and keep the whole `Centrheum-asztali` folder together.

- **Mac:** double-click `start-mac.command`. If macOS blocks it on first launch, go to System Settings → Privacy & Security and click “Open Anyway”. This is needed only once.
- **Windows:** double-click `start-windows.bat`. If “Windows protected your PC” appears, click “More info”, then “Run anyway”.

The app opens in your browser at `http://127.0.0.1:8787`. After signing in, choose a module. Keep the console window open while you work.

## Upgrading from v1

1. Before upgrading, click **Mentés most** (Save now) in v1.
2. Close the app, replace the `Centrheum-asztali` program folder with the new one and start the app. The data folder is separate and stays in place.
3. On first start, the database is upgraded. After that, v1 can no longer open it: it stops without changing anything. To go back to v1, restore the backup made before the upgrade; data entered after the upgrade are not in it.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar). Disk encryption (FileVault or BitLocker) is recommended. At the end of each clinic session, click **Mentés most** (Save now). Full details are in `README.md` and `LoSCAT-README.md` inside the zip (in Hungarian).

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers. The LoSCAT was developed by Arkachaisri, Torok and colleagues (2009–2013); the Hungarian translation of its anchors is our own and has not been validated.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.
