# Install or update Ryoma Karaoke Hub

Open the [latest release](https://github.com/gurutto-manila/ryoma-karaoke-hub-releases/releases/latest), expand **Assets**, and choose the package for the device that will run Ryoma.

## Windows

1. Quit Ryoma Karaoke Hub if it is open.
2. Download the Windows x64 `.msi` and open it. Follow Windows Installer.
3. Open Ryoma Karaoke Hub and confirm the new version in **Settings → About**. Use your existing activation on the same PC.

For a normal in-place update, open **Settings → About → App updates**. If the installer download is incomplete, use the MSI from **Assets** to upgrade the existing installation.

The current Windows MSI has no Authenticode signature. Windows may display **Unknown publisher**. Download from this repository and verify the MSI against **SHA256SUMS.txt** before opening it.

## macOS

1. Quit Ryoma and open the macOS `.dmg`.
2. Drag **Ryoma Karaoke Hub** into **Applications**. Replace the older app if Finder asks during an update.
3. Open Ryoma from **Applications** and use the same Full Library passphrase if prompted.

The desktop Player targets macOS 12 or later on Intel and Apple Silicon. If macOS requires approval to open it, verify the checksum first and use [Apple’s instructions for opening a trusted app](https://support.apple.com/en-us/102445).

## Linux

1. Extract the playback `.zip` and open Terminal in the extracted **Ryoma-Karaoke-Hub** folder.
2. Run the installer.

   ```sh
   bash tools/install-browser-stage.sh
   ```

3. Run the start command printed by the installer, then open the printed **Stage** URL. Select **Enable playback**.
4. For the licensed Full Library, follow the included `docs/browser-stage-install.md` for Python and FluidSynth, then start with `--full-library` and keep the same passphrase on future launches.

To update, run the installer from the new bundle using your existing installation location.

## Android phone, Android TV, and Google TV

1. Download the **Ryoma Karaoke Hub** APK to the phone, or transfer that APK to the TV by USB or another file-transfer method you already use.
2. Open the APK with your file manager. If Android asks, allow that app to install the verified package.
3. Open **Ryoma Karaoke Hub**. If you already activated this Player, install the matching signed update over your existing copy.

Use **Dashboard → About → App updates** for an in-app update. If Android reports a signature conflict, keep the existing app in place and [report the version and exact message](https://github.com/gurutto-manila/ryoma-karaoke-hub-releases/issues/new/choose).

## Android Remote and Web Controller

Install **Ryoma Karaoke Remote** on the phone that will control the Player. Connect the phone and Player to the same Wi-Fi, launch the Player, then use its join QR code or address. The same QR code opens the Web Controller in a phone browser. The Android Remote displays its installed version below the app title. Use **App updates** in the song catalog to check for a new APK, or install the Remote APK from the latest release over your existing copy. The Web Remote displays its version in the browser and updates when you update the Player and reload the page.

## Verify your download

Compare the downloaded file’s SHA-256 to the matching line in **SHA256SUMS.txt** under the release’s **Assets**. Replace `FILE` in these commands with the downloaded filename.

Windows PowerShell

```powershell
Get-FileHash -LiteralPath 'FILE' -Algorithm SHA256
```

macOS

```sh
shasum -a 256 'FILE'
```

Linux

```sh
sha256sum 'FILE'
```

If the checksum differs, discard that copy and download it again from the release page.
