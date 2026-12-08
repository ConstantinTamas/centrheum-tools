# Centrheum desktop app

**Version 1.3** (7 December 2026): JADAS, LoSCAT and SLEDAI tools.

The JADAS tool is first used in the clinic on 7 December 2026. The LoSCAT tool has been checked with fictitious data only and has not yet been used in the clinic. The SLEDAI tool has been checked with fictitious data only and has not yet been used in the clinic.

## What it is

A local desktop app for paediatric rheumatology clinics that runs without an internet connection. It contains three tools:

- **JADAS:** a disease activity calculator for juvenile idiopathic arthritis (JIA): it gives the cJADAS-10, the JADAS-10 and the JADAS-71, and classifies the disease activity state by the 2021 ACR cutoffs.
- **LoSCAT:** patient log and follow-up in localised scleroderma: it records the 18 × 6 regional scores and the physician global assessments (PGA), calculates the mLoSSI, the LoSDI and the activity state (LoSCAT scoring v1.5), optionally records lesion width and length region by region and flags measured growth beside N/E, and shows a timeline, a regional heat map, a lesion overview, treatments and screening reminders.
- **SLEDAI:** a disease activity calculator for childhood SLE: it gives the SLEDAI-2K and the clinical SLEDAI-2K (without serology), shows which criteria of the childhood treatment targets (cLLDAS, cCR and cCR-0) are met, compares each visit with the previous one and plots the SLEDAI-2K over time.

The app's interface is in Hungarian and English.

The web versions, which store no data, are available in English and Hungarian on Centrheum:

- English: [JADAS calculator](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/), [User guide](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/user-guide/), [Background and reliability](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/background/); [LoSCAT](https://www.centrheum.com/healthcare-professionals/tools/loscat/); [SLEDAI calculator](https://www.centrheum.com/healthcare-professionals/tools/sledai-calculator/)
- Hungarian: [JADAS-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/), [Használati útmutató](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/utmutato/), [Háttér és megbízhatóság](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/hatter/); [LoSCAT](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/loscat/); [SLEDAI-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/sledai-kalkulator/)

## Download

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip (288 kB)

SHA-256: `02f1fd7fd5dce2958079280755e64de351b6d93eca01dad8b52e5663b637d0fe`

After downloading, check that the command below prints this value:

- Mac (Terminal): `shasum -a 256 Centrheum-asztali.zip`
- Windows (Command Prompt): `certutil -hashfile Centrheum-asztali.zip SHA256`

Unzipped, it gives the `Centrheum-asztali` folder.

## Requirements

Python 3.9 or later from [python.org](https://www.python.org/downloads/). On Windows, tick “Add python.exe to PATH” during installation. No external Python packages and no internet connection are needed.

## Starting the app

Unzip the file into a local folder that is not synchronised with a cloud service and is not on a network drive, and keep the whole `Centrheum-asztali` folder together.

- **Mac:** double-click `start-mac.command`. On first launch, macOS may say that it cannot verify “start-mac.command” and will not open it, because the app is not signed by Apple. Click **Done** (not “Move to Bin”), open **System Settings → Privacy & Security**, scroll down to the message about “start-mac.command”, click **Open Anyway** and confirm with your password or Touch ID. This is needed only once. Alternatively, start it from Terminal without this step: `python3 ~/Centrheum-asztali/centrheum_asztali.py` (if the folder is in your home folder).
- **Windows:** extract the zip first (right-click → Extract All); do not start the app from inside the zip. Then double-click `start-windows.bat`. Because the app is not signed, Windows may show a security warning on first start: if “Windows protected your PC” appears, click **More info**, then **Run anyway**; if “The publisher could not be verified” appears, click **Run**. To avoid the warning, before extracting, right-click the zip → Properties → tick **Unblock** → OK.

The app opens in your browser at `http://127.0.0.1:8787`. If port 8787 is occupied, it automatically uses the next free port up to 8796; the console window shows the address. After signing in, choose a tool. Keep the console window open while you work.

## Updating to a new version

1. **Make a backup:** in the old version, click **Mentés most** (Back up now), then copy the backup file it creates (in the `mentesek/` folder inside the data folder) to another place, for example an external drive.
2. Close the app (the console window).
3. Unzip the new zip and replace the old `Centrheum-asztali` folder with it. Leave the data folder alone (Mac: `~/Library/Application Support/Centrheum-asztali/`, Windows: `%LOCALAPPDATA%\Centrheum-asztali\`).
4. Start the new version. On first start, the database is updated.

After an update, an earlier version may not be able to open the database, so step 1 matters. Version 1.3 updates the LoSCAT part of the database; version 1.2.1 and earlier then refuse to open it and leave it unchanged.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar) or on a network drive: the SQLite database can be damaged there. The app warns you if it detects such a location. At the end of each clinic session, click **Mentés most** (Back up now). Full details are in `README.md` (JADAS, SLEDAI and the shared parts) and `LoSCAT-README.md` inside the zip.

**Protecting the data:** the app’s password protects the app’s interface; it does not encrypt the database. Anyone with access to the computer and your user account can set a new password and open the data. The data are therefore protected by the computer’s own security: your user account password and disk encryption (FileVault on a Mac, BitLocker on Windows). Use the app on a secure computer approved for patient data.

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers. The LoSCAT was developed by Arkachaisri, Torok and colleagues (2009–2013); the Hungarian translation of its anchors is our own and has not been validated. The SLEDAI-2K was published by Gladman and colleagues (2002); the childhood treatment targets (cLLDAS, cCR and cCR-0) were published by Smith and colleagues (2023 and 2024) and endorsed by PReS.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.

## Contact

Questions or problems: open an issue at https://github.com/ConstantinTamas/centrheum-tools/issues (this page is public: please do not include patient data), or use the contact address on the Centrheum tools page: https://www.centrheum.com/healthcare-professionals/tools/
