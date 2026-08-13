## Requirements:
- Windows 10/11 64bit
- 100GB Free Storage
- Steam Account that owns Destiny 2

## Recommended:
- Add an exclusion of the game folder to windows defender.
- Add an exclusion or disable smart app control.

## Important
- Pick an empty folder, the game will be installed there
- The steam username is the same you use to sign in, not the on on your profile

## Installing
Use the [installer](https://github.com/stanuwu/SunriseInstaller/releases/latest).

## Manual Install
1. Download Steam Depot Downloader ([here](https://github.com/SteamRE/DepotDownloader/releases/download/DepotDownloader_3.4.0/DepotDownloader-windows-x64.zip))
2. Download both required depots to the same folder

replace \<steam-username\> with your steam username

replace \<install-location\> with path to where you want to install

wait for the first command to finish before doing the second
```
.\DepotDownloader.exe -app 1085660 -depot 1085661 -manifest 7180122903232116872 -dir <install-location> -username <steam-username> -remember-password -qr -os windows -osarch 64

.\DepotDownloader.exe -app 1085660 -depot 1085662 -manifest 2210332166360342287 -dir <install-location> -username <steam-username> -remember-password -os windows -osarch 64
```
3. Download the latest dll from [releases](https://github.com/stanuwu/Sunrise/releases/latest)
4. Replace the file `<game>\bin\x64\steam_api64.dll` with the downloaded file
5. Start the game through destiny2.exe in the game folder