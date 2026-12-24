# Mahvel Casuals Edition

A community mod for **Ultimate Marvel vs. Capcom 3**. Requires your own Steam installation of the game.

## Windows — install from inside UMVC3 (preview)

**[Download Mahvel Casuals Edition Public for Windows](https://github.com/BreadUSCG/mahvel-casuals-edition/releases/download/v2026.12.14-public.2/Mahvel-Casuals-Public-Windows.zip)** · 45.3 MiB · No separate launcher EXE or GitHub login required.

1. Install Ultimate Marvel vs. Capcom 3 through Steam. Use a clean, writable game folder. Close the game first. Keep Beta and other modpacks in separate folders.
2. In Steam, right-click the game and choose **Manage → Browse local files**.
3. Extract the ZIP to a temporary folder. Copy **dinput8.dll**, **MahvelUpdateCheck.asi** and the entire **Mahvel** folder next to **umvc3.exe**. Stop if any of those already exist. Do not overwrite an existing loader.
4. Start the game normally from Steam. Wait for the Public prompt, select **Install now**, then confirm. Allow about 13 GB for the download and 50 GB of free space. The updater closes the game, backs up managed files, installs and verifies Public, then requests a restart. If it does not reopen, launch it from Steam.
5. Future launches check automatically. Press **F5** while the game is active to check or verify files. Keep your own backup of any modified game files.

This ZIP contains an ASI plugin, loader and runtime. It runs code on your PC and uses Windows PowerShell to open the update window. If the prompt does not appear, press **F5** and check **.umvc3-updater/integrated.log**. Do not weaken Windows security settings. The installer and update checks passed isolated tests. A complete launch and restart through Steam still need confirmation.

Before installing the full mod, remove the three copied items to undo setup. After installation, removing those items alone does not restore the original game.

### Optional Windows launcher

[Existing Windows launcher ZIP](https://github.com/BreadUSCG/mahvel-casuals-edition/releases/download/updater-v3.4.1/UMVC3-Updater.zip) for players who prefer the separate application or already use it. Extract the complete ZIP outside the game folder, open UMVC3-Updater.exe and select the game folder. Choose one installation method.

## Steam Deck / SteamOS

**[Download Steam Deck setup](https://github.com/BreadUSCG/mahvel-casuals-edition/releases/download/deck-v1.3.2/Mahvel-SteamDeck-Setup.zip)**

1. Install UMVC3 through Steam and keep your working Proton selection.
2. Switch to Desktop Mode. Download and extract the entire setup ZIP.
3. Open **Install-Mahvel.desktop**. KDE may ask you to trust or execute it. Alternatively, run **install.sh** in Konsole.
4. Open the launcher and select your UMVC3 folder. No GitHub sign-in is needed.
5. Install the update. In **Setup**, copy the Steam launch option and paste it into UMVC3's Steam Properties. Save any previous launch options first.
6. Return to Gaming Mode and use the normal UMVC3 Steam entry. Do not force Proton on the native updater itself.

The Linux package and core updater tests pass, but this public build has not been tested on a physical Deck. Controller focus on startup still needs device confirmation. Android / AYN Thor is experimental and is not supported by this SteamOS package.

## Keep Beta and Public side by side

In the **Beta launcher 1.4.0 or newer**, open **Setup → Install / Open Public Copy**. It creates a separate sibling game folder and reuses only files that match the published Public release. Public then installs any missing files without GitHub sign-in.

Copy the Steam launch option from Setup into the normal UMVC3 entry's Steam Properties. On launch you can choose Beta or Public. Separate **Mahvel Casuals Edition Beta** and **Mahvel Casuals Edition Public** desktop shortcuts are also created; add them to Steam if desired. Game files and updater settings stay separate; Steam saves and the Proton prefix are shared.

Beta is the private development build. Public changes only when a public release is published.

## Updates and troubleshooting

Public launcher versions: Windows **3.4.1**, SteamOS **1.3.2**. Older private launchers continue to use the private repository; install these public packages to switch.

The launcher downloads and verifies the appropriate files. The `pack-*.zip` files on game releases are managed data, not manual installers. Future updates reuse unchanged files. Keep backups until you have tested the game.

For problems, open an issue with your platform, launcher/build version, character and move, exact error and reproduction steps. Remove account information from logs. Never post GitHub tokens or device sign-in codes.

Publication verifies package hashes and download behavior. It does not certify every character, matchup or device. Some character-specific crashes and compatibility issues remain under investigation.

This is an unofficial community project, not affiliated with Capcom or Marvel. Original game and third-party material remain the property of their respective owners. No blanket license is granted for third-party assets.
