# Centrheum desktop app

**Version 1.1.2** (7 December 2026): JADAS and LoSCAT modules.

The JADAS module is first used in the clinic on 7 December 2026. The LoSCAT module has been checked with fictitious data only and has not yet been used in the clinic.

## What it is

A local desktop app for paediatric rheumatology clinics that runs without an internet connection. It contains two modules:

- **JADAS:** a disease activity calculator for juvenile idiopathic arthritis (JIA): it gives the cJADAS-10, the JADAS-10 and the JADAS-71, and classifies the disease activity state by the 2021 ACR cutoffs.
- **LoSCAT:** patient log and follow-up in localised scleroderma: it records the 18 × 6 regional scores and the physician global assessments (PGA), calculates the mLoSSI, the LoSDI and the activity state (LoSCAT scoring v1.5), and shows a timeline, a regional heat map, treatments and screening reminders.

The app's interface is in Hungarian and English.

The web versions, which store no data, are available in English and Hungarian on Centrheum:

- English: [JADAS calculator](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/), [User guide](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/user-guide/), [Background and reliability](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/background/); [LoSCAT](https://www.centrheum.com/healthcare-professionals/tools/loscat/)
- Hungarian: [JADAS-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/), [Használati útmutató](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/utmutato/), [Háttér és megbízhatóság](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/hatter/); [LoSCAT](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/loscat/)

## Download

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip (193 kB)

SHA-256: `fe6bd27ea112d1c61641a22ba77c1f65f3b46e95f63a5bfbf8280df547a7b0a7`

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

The app opens in your browser at `http://127.0.0.1:8787`. If port 8787 is occupied, it automatically uses the next free port up to 8796; the console window shows the address. After signing in, choose a module. Keep the console window open while you work.

## Updating to a new version

1. **Make a backup:** in the old version, click **Mentés most** (Back up now), then copy the backup file it creates (in the `mentesek/` folder inside the data folder) to another place, for example an external drive.
2. Close the app (the console window).
3. Unzip the new zip and replace the old `Centrheum-asztali` folder with it. Leave the data folder alone (Mac: `~/Library/Application Support/Centrheum-asztali/`, Windows: `%LOCALAPPDATA%\Centrheum-asztali\`).
4. Start the new version. On first start, the database is updated.

After an update, an earlier version may not be able to open the database, so step 1 matters.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar): a synchronised SQLite database can be damaged. At the end of each clinic session, click **Mentés most** (Back up now). Full details are in `README.md` and `LoSCAT-README.md` inside the zip.

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers. The LoSCAT was developed by Arkachaisri, Torok and colleagues (2009–2013); the Hungarian translation of its anchors is our own and has not been validated.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.

## Contact

Questions or problems: open an issue at https://github.com/ConstantinTamas/centrheum-tools/issues (this page is public: please do not include patient data), or use the contact address on the Centrheum tools page: https://www.centrheum.com/healthcare-professionals/tools/
