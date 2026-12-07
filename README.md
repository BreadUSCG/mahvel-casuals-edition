# Mahvel Casuals Edition

A community mod for **Ultimate Marvel vs. Capcom 3**. Requires your own Steam installation of the game.

## Download for Windows

**[Download the Windows launcher ZIP](https://github.com/BreadUSCG/mahvel-casuals-edition/releases/download/updater-v3.4.1/UMVC3-Updater.zip)**

1. Install Ultimate Marvel vs. Capcom 3 through Steam.
2. Download the ZIP above and extract **all** files into a writable folder.
3. Run **UMVC3-Updater.exe**. Keep its bundled files together.
4. No GitHub account, sign-in, device code, or repository invitation is needed.
5. Select the folder containing your installed **umvc3.exe**. Close the game and install the available update.
6. When installation completes, select **Play**. Use **Check for Updates** for later builds.

The first installation may download many gigabytes. Leave enough storage for downloads and verified backups. Personal game settings and saves are preserved. Windows may ask for administrator permission when updating a protected Steam library.

**Do not use Enable-Auto-Updates.exe for a fresh installation.** The complete launcher ZIP is the correct starting point.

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
