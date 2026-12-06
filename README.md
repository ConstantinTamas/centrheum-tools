# Centrheum desktop app

**Version 1** (6 December 2026). First use in the clinic: 7 December 2026.

## What it is

A local desktop app for paediatric rheumatology clinics that runs without an internet connection. It currently contains the JADAS module, a disease activity calculator for juvenile idiopathic arthritis (JIA): it gives the cJADAS-10, the JADAS-10 and the JADAS-71, and classifies the disease activity state by the 2021 ACR cutoffs. The app's interface is currently in Hungarian.

The web version, which stores no data, is available in English and Hungarian on Centrheum:

- English: [JADAS calculator](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/), [User guide](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/user-guide/), [Background and reliability](https://www.centrheum.com/healthcare-professionals/tools/jadas-calculator/background/)
- Hungarian: [JADAS-kalkulátor](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/), [Használati útmutató](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/utmutato/), [Háttér és megbízhatóság](https://www.centrheum.com/hu/egeszsegugyi-szakemberek/eszkozok/jadas-kalkulator/hatter/)

## Download

Direct link: https://github.com/ConstantinTamas/centrheum-tools/releases/latest/download/Centrheum-asztali.zip

SHA-256: `e1876a42f3c789a084725e23afffa69be482967cc274cdacc9e3a0f5cd9a690a`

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

The app opens in your browser at `http://127.0.0.1:8787`. Keep the console window open while you work.

## Data

Data stay on your own computer (127.0.0.1); the app does not use the cloud. The data folder is:

- Mac: `~/Library/Application Support/Centrheum-asztali/`
- Windows: `%LOCALAPPDATA%\Centrheum-asztali\`

Do not put the app or its data in a folder synchronised with a cloud service (iCloud, OneDrive, Dropbox, Google Drive or similar). Disk encryption (FileVault or BitLocker) is recommended. At the end of each clinic session, click **Mentés most** (Save now). Full details are in the `README.md` inside the zip (in Hungarian).

## Licence

The code is released under the MIT licence; see [LICENSE](LICENSE). The licence covers the code only. The JADAS was developed by Consolaro and colleagues (Istituto Giannina Gaslini, Genoa); the JADAS remains the work of its developers.

## Disclaimer

The app is a calculation aid; clinical decisions remain the physician’s responsibility.

## Use of artificial intelligence

The code was written by Codex (OpenAI) and reviewed by Claude (Anthropic). This description was written with the help of artificial intelligence.
