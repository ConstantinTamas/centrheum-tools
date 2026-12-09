# Centrheum desktop app

**Version 1.3.1** (2026-12-09): JADAS, LoSCAT and SLEDAI tools.

The JADAS tool has been used in the clinic since 7 December 2026. The LoSCAT tool has been checked with fictitious data only and has not yet been used in the clinic. The SLEDAI tool has been checked with fictitious data only and has not yet been used in the clinic.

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

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip (782 kB)

SHA-256: `bb378d9644fcd1099cd7c642878f1714e75de12af07d0ae0dc4c9a50f56f292b`

After downloading, check that the command below prints this value:

- Mac (Terminal): `shasum -a 256 Centrheum-asztali.zip`
- Windows (Command Prompt): `certutil -hashfile Centrheum-asztali.zip SHA256`

Unzipped, it gives the `Centrheum-asztali` folder.

## Requirements

Python 3.9 or later is required. On Mac the app looks for Python from python.org or Homebrew, then for the system Python if the command line developer tools are installed. If no suitable Python is found, the dialog’s **python.org** button opens the download page. On Windows, tick **Add python.exe to PATH** in the python.org installer. No additional Python packages or internet connection are needed to run the app.

## Starting the app

Extract the zip to a local folder that is not synchronised with a cloud service or on a network drive.

- **Mac:** drag **CentRheum Tools** from the extracted folder to **Applications**. Open it there, from Launchpad, or by searching for its name in Spotlight. To keep it in the Dock, drag it there from Applications. No Terminal window opens: the program runs in the background, without a Dock icon, and opens in your browser. On first start, macOS may decline to open the unsigned app. Click **Done**. In **System Settings → Privacy & Security**, find the message for **CentRheum Tools**, choose **Open Anyway** and confirm.
- **Windows:** use **Extract All**, keep the extracted folder together and double-click `start-windows.bat`. With a suitable Python and `pyw` or `pythonw`, no console window stays open. Otherwise the console launcher runs. On first start, if Windows shows “Windows protected your PC”, choose **More info → Run anyway**. If it says the publisher could not be verified, click **Run**.
- **Windows shortcuts:** after signing in, use **Settings → Add to the Start menu** or **Add a desktop shortcut** on the start page. The shortcut is named **CentRheum Tools**. After moving the program folder, click the button again. If it reports an error, the “Installation and start-up” section of the packaged README describes the manual steps.

The browser opens at the actual local address, normally `http://127.0.0.1:8787`. If that port is in use, the program tries the next ports up to 8796. Starting again with the same data folder opens the running program.

On first use, enter your initials (2–4 letters) on the start page. “Use without a password” is selected by default. To use a shared password, choose “Protect with a password” and enter at least 8 characters twice. You can turn the password on or off later in Settings on the start page. Turning it off requires the current password. Updating keeps your existing password. Then choose a tool.

## Stopping

Save the visit you are working on. Click **Stop the program** on the start page or at the bottom of any tool page and confirm. With a console launcher you can also press Ctrl+C or close its window. After eight hours of inactivity the program stops automatically. If you leave a tab open, you can continue and save from it after restarting at the same address, provided your session is still valid.

## Updating to a new version

1. In the old version click **Back up now**. Copy the backup from `mentesek/` in the data folder to another location as well.
2. Choose **Stop the program** and close its browser tabs. If the old version has no stop button, close its console window.
3. Extract the new zip. On Mac, replace **CentRheum Tools** in **Applications**. If you previously used `start-mac.command`, drag the new app to Applications and open it there. On Windows, replace the old program folder with the new one.
4. Open the new version. It updates the database on first start. The default data folder is the same. If you use a custom data folder, start with the same `--data-dir` option.

To return to v1.3, use that version with the pre-update backup restored to a separate data folder.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar) or on a network drive: the SQLite database can be damaged there. The app warns you if it detects such a location. At the end of each clinic session, click **Mentés most** (Back up now). Full details are in `README.md` (JADAS, SLEDAI and the shared parts) and `LoSCAT-README.md` inside the zip.

**Protecting the data:** The password protects the app’s interface and does not encrypt the database; the data are protected by the computer’s sign-in and disk encryption (FileVault, BitLocker). Anyone with access to the computer and your user account can set a new password and open the data. Use the app on a secure computer approved for patient data.

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers. The LoSCAT was developed by Arkachaisri, Torok and colleagues (2009–2013); the Hungarian translation of its anchors is our own and has not been validated. The SLEDAI-2K was published by Gladman and colleagues (2002); the childhood treatment targets (cLLDAS, cCR and cCR-0) were published by Smith and colleagues (2023 and 2024) and endorsed by PReS.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.

## Contact

Questions or problems: open an issue at https://github.com/ConstantinTamas/centrheum-tools/issues (this page is public: please do not include patient data), or use the contact address on the Centrheum tools page: https://www.centrheum.com/healthcare-professionals/tools/
