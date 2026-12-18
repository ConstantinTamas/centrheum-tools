# Centrheum desktop app

**Version 1.4.0** (2026-12-18): JADAS, LoSCAT, SLEDAI and HLH/MAS tools.

The tools have been checked with fictitious data only and have not yet been used in the clinic.

## What it is

A local desktop app for paediatric rheumatology clinics that runs without an internet connection. It contains four tools:

- **JADAS:** a disease activity calculator for juvenile idiopathic arthritis (JIA): it gives the cJADAS-10, the JADAS-10 and the JADAS-71, and classifies the disease activity state by the 2021 ACR cutoffs.
- **LoSCAT:** patient log and follow-up in localised scleroderma: it records the 18 × 6 regional scores and the physician global assessments (PGA), calculates the mLoSSI, the LoSDI and the activity state (LoSCAT scoring v1.5), optionally records lesion width and length region by region and flags measured growth beside N/E, and shows a timeline, a regional heat map, a lesion overview, treatments and screening reminders.
- **SLEDAI:** a disease activity calculator for childhood SLE: it gives the SLEDAI-2K and the clinical SLEDAI-2K (without serology), shows which criteria of the childhood treatment targets (cLLDAS, cCR and cCR-0) are met, compares each visit with the previous one and plots the SLEDAI-2K over time.
- **HLH/MAS:** save several assessments on the same day, compare two or three results within one episode and export pseudonymized research data with hours since the first assessment in each episode.

The app’s interface is in Hungarian and English.

The web versions, which store no data, are available in English and Hungarian on Centrheum:

- English: [JADAS calculator](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/), [User guide](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/user-guide/), [Background and reliability](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/background/); [LoSCAT](https://www.centrheum.com/healthcare-professionals/tools/loscat/); [SLEDAI calculator](https://www.centrheum.com/healthcare-professionals/tools/sledai-calculator/)
- Hungarian: [JADAS-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/), [Használati útmutató](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/utmutato/), [Háttér és megbízhatóság](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/hatter/); [LoSCAT](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/loscat/); [SLEDAI-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/sledai-kalkulator/)

## Download

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip (995 kB)

SHA-256: `5a3f6b11c4e323afe422be7c308628a323908bb4027086e9da68972d083a07ee`

After downloading, check that the command below prints this value:

- Mac (Terminal): `shasum -a 256 Centrheum-asztali.zip`
- Windows (Command Prompt): `certutil -hashfile Centrheum-asztali.zip SHA256`

The extracted `Centrheum-asztali` folder contains the **CentRheum Tools** Mac app, the short bilingual `README.txt` and the `Windows` program folder.

## Requirements

Python 3.9 or later is required. On Mac the app looks for Python from python.org or Homebrew, then for the system Python if the command line developer tools are installed. If no suitable Python is found, the dialog’s **python.org** button opens the download page. On Windows, tick **Add python.exe to PATH** in the python.org installer. No additional Python packages or internet connection are needed to run the app.

## Starting the app

Extract the zip to a local folder that is not synchronised with a cloud service or on a network drive.

- **Mac:** drag **CentRheum Tools** from the extracted folder to **Applications**. Open it there, from Launchpad, or by searching for its name in Spotlight. To keep it in the Dock, drag it there from Applications. No Terminal window opens: the program runs in the background, without a Dock icon, and opens in your browser. After starting the app from Applications, you can move the extracted folder and the zip to the Trash. On first start, macOS may decline to open the unsigned app. Click **Done**. In **System Settings → Privacy & Security**, find the message for **CentRheum Tools**, choose **Open Anyway** and confirm.
- **Windows:** use **Extract All**, open the `Windows` folder and double-click `start-windows.bat`. Keep the `Windows` folder. The launcher looks for a suitable Python with `pyw` or `pythonw` for windowless start-up. It falls back to the console launcher. On first start, if Windows shows “Windows protected your PC”, choose **More info → Run anyway**. If it says the publisher could not be verified, click **Run**.
- **Windows shortcuts:** after signing in, use **Settings → Add to the Start menu** or **Add a desktop shortcut** on the start page. The shortcut is named **CentRheum Tools**. After moving the program folder, click the button again. If the button reports an error, right-click `start-windows.bat` in the `Windows` folder and choose **Send to → Desktop (create shortcut)**. Rename the shortcut **CentRheum Tools**. In **Properties → Change Icon**, select `centrheum-tools.ico` from the same folder.

For v1.4.0, the Windows launchers were compared with v1.3.5 on macOS. A simulated shortcut check confirmed the same target, working folder and icon when updating in place. The batch files were not run on a Windows computer.

The browser opens at the actual local address, normally `http://127.0.0.1:8787`. If that port is in use, the program tries the next ports up to 8796. Starting again with the same data folder opens the running program.

On first use, enter your initials (2–4 letters) on the start page. “Use without a password” is selected by default. To use a shared password, choose “Protect with a password” and enter at least 8 characters twice. You can turn the password on or off later in Settings on the start page. Turning it off requires the current password. Updating keeps your existing password. Then choose a tool. On Mac and Windows, a first-time setup tip explains which downloaded files you can remove and which to keep.

## Stopping

Save the visit you are working on. Click **Stop the program** on the start page or at the bottom of any tool page and confirm. With a console launcher you can also press Ctrl+C or close its window. After eight hours of inactivity the program stops automatically. If you leave a tab open, you can continue and save from it after restarting at the same address, provided your session is still valid.

## Updating to a new version

**Is there a newer version?** The program does not connect to the internet and does not check for updates by itself. The **Updates** row under **Settings** on the start page shows the running version and its release date. Its **Download page** button opens the GitHub release page, and **Update steps (installation guide)** opens the installation guide; both open in your browser. If the running version is more than three months old, a reminder appears at the top of the start page.

Save your visit in the old program, click **Back up now** and copy the backup to another location. Choose **Stop the program** and close its browser tabs. If your version has no stop button, close its console window.

**Mac:** extract the new zip and replace **CentRheum Tools** in **Applications**. If you previously used `start-mac.command`, drag the new app to Applications and open it there. The default data folder is the same. If you use `--data-dir`, keep using that path.

**Windows, from v1.3.2, v1.3.3, v1.3.4 or v1.3.5:** delete the old program folder, for example `C:\Users\(your name)\Centrheum-asztali`. Leave your data folder, normally `AppData\Local\Centrheum-asztali` in your user folder, in place. Extract the new zip to the same place, open the `Windows` folder inside `Centrheum-asztali` and double-click `start-windows.bat`. If the program folder is in the same place, your shortcuts still point to the same launcher and icon. If you move it, create new shortcuts under **Settings**. If you keep a custom data folder inside the old program folder, leave both in place and extract the new zip elsewhere.

**Windows, from v1.3.1 or earlier**

1. Delete or rename the old **program folder**, for example `C:\Users\(your name)\Centrheum-asztali`. Leave your **data folder**, normally `AppData\Local\Centrheum-asztali` in your user folder, in place. If you keep a custom data folder inside the old program folder, leave both in place and extract the new zip elsewhere.
2. Extract the new zip into a fresh folder. Open the `Windows` folder inside `Centrheum-asztali` and double-click `start-windows.bat`. Keep the `Windows` folder. If you use `--data-dir`, start with the same option and path as before.
3. Delete your old Start menu and desktop shortcuts. They point to the old program location. On the new start page, use **Settings → Add to the Start menu** or **Add a desktop shortcut** to create replacements.

If you extracted the new zip over a v1.3.1 or earlier program folder, the `start-windows.bat` left beside the `Windows` folder still starts the old program. The new start page warns you if it finds the old program there. After cleanup the extracted folder should contain only **CentRheum Tools**, `README.txt` and `Windows`.

Version 1.3.2 and earlier cannot open a database once version 1.3.3 or later has opened it, because the SLEDAI data gained a new field; the refusal leaves all stored data and schema versions intact. Versions 1.3.3, 1.3.4 and 1.3.5 can open a database that 1.4.0 has opened. To return to version 1.3.2 or earlier, restore the backup made with that version before updating, in a separate data folder.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud and makes no internet connection. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar) or on a network drive: the SQLite database can be damaged there. The app warns you if it detects such a location. The program makes a daily copy at start-up and on the first save of a new day while running, in mentesek/automatikus. The program makes a backup every day and keeps the last 14 daily backups. From time to time, also copy the backups to another place (for example an encrypted USB drive). Full details are in `README.md` (JADAS, SLEDAI and the shared parts) `LoSCAT-README.md` and `HLH-MAS-README.md` in the `Windows` folder.

**Protecting the data:** In passwordless mode the program opens only when started from its icon, so other users of the computer cannot reach it. The password protects the app’s interface and does not encrypt the database; the data are protected by the computer’s sign-in and disk encryption (FileVault, BitLocker). Anyone with access to the computer and your user account can set a new password and open the data. Use the app on a secure computer approved for patient data.

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers. The LoSCAT was developed by Arkachaisri, Torok and colleagues (2009–2013); the Hungarian translation of its anchors is our own and has not been validated. The SLEDAI-2K was published by Gladman and colleagues (2002); the childhood treatment targets (cLLDAS, cCR and cCR-0) were published by Smith and colleagues (2023 and 2024) and endorsed by PReS.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.

## Contact

Questions or problems: open an issue at https://github.com/ConstantinTamas/centrheum-tools/issues (this page is public: please do not include patient data), or use the contact address on the Centrheum tools page: https://www.centrheum.com/healthcare-professionals/tools/
