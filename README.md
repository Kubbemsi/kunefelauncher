# KunefeSMP Launcher

![KunefeSMP](kunefe.png)

A custom Minecraft client launcher for connecting to the KunefeSMP server. It is written in Python and CustomTkinter and can be packaged for Windows, Linux, and macOS.

- **Server:** `oyna.kunefesmp.com.tr`
- **Default Minecraft version:** `1.21.1`
- **Supported version range:** Minecraft `1.21` and later
- **Launcher version:** `4.7`

## Features

- Login and registration with a KunefeSMP account, plus a remember me option
- Select, download, and install Minecraft versions and Fabric
- Select mods and shaders from Modrinth
- Manage Kunefe resource packs and custom skins
- RAM and FPS/optimization profiles
- Server status check and direct server connection
- Monitor the game process and keep the game running when the launcher closes
- Packaging support for Windows, Linux, and macOS

## Requirements

To run from source:

- **Python 3.12** (the version used in the GitHub Actions build environments)
- **Tkinter** — usually included with Python; on Linux, `python3-tk` may also be required
- **Java 21 (JRE)** — required to run Minecraft `1.21.1` and later versions
- **Internet connection** — for account operations, version/mod downloads, and server connection

Check the Java version with:

```bash
java -version
```

## Run from source

### Windows (PowerShell)

```powershell
git clone https://github.com/Kubbemsi/kunefe-launcher.git
cd kunefe-launcher
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install customtkinter minecraft-launcher-lib psutil pillow requests
python launcher.py
```

### Linux / macOS

```bash
git clone https://github.com/Kubbemsi/kunefe-launcher.git
cd kunefe-launcher
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install customtkinter minecraft-launcher-lib psutil pillow requests
python launcher.py
```

If Tkinter is missing on Linux, install `python3-tk`, `python3-tkinter`, or `tk`, depending on your distribution.

## Build

### Windows — PyInstaller

```powershell
pip install pyinstaller
pyinstaller --noconfirm --clean --windowed --name KunefeLauncher --icon kunefe.ico --add-data "kunefe.ico:." --add-data "skins:skins" --add-data "resourcepacks:resourcepacks" --collect-all customtkinter --collect-all minecraft_launcher_lib --collect-all PIL --collect-all psutil launcher.py
```

The generated file is located in the `dist/` directory.

### Linux — AppImage

For Ubuntu/Debian, install the required packages:

```bash
sudo apt update
sudo apt install python3 python3-venv python3-tk openjdk-21-jre
```

`appimagetool` must be available on `PATH`. Then run:

```bash
APP_VERSION=4.7 bash appimage/build-appimage.sh
```

Output:

```text
dist/KunefeSMP-Launcher-4.7-x86_64.AppImage
```

Details: [`appimage/README.md`](appimage/README.md)

### Linux — Flatpak

```bash
bash flatpak/build-flatpak.sh
```

Installation and usage details: [`flatpak/README-LINUX.md`](flatpak/README-LINUX.md)

### macOS — DMG

The `.github/workflows/build-macos.yml` workflow builds the `.app` package and DMG file with PyInstaller. You can also run the **Build macOS DMG** workflow manually from GitHub Actions.

## Project structure

```text
launcher.py                 Main launcher application
kunefe.ico, kunefe.png      Application icons
skins/                      Custom skin files
resourcepacks/              Resource pack files
appimage/                   AppImage build script and dependencies
flatpak/                    Flatpak build and installation scripts
.github/workflows/          Linux and macOS build workflows
kunefe-menu/                Server menu plugin
kunefe-komut/               Server command plugin
kunefe-bot-plugin/          Server bot plugin
*.html                      Web pages and launcher interfaces
```

## User data

Launcher data is stored in the following directories, depending on the operating system:

- **Windows:** `%USERPROFILE%\.kunefesmp\`
- **Linux:** `$XDG_DATA_HOME/kunefesmp` if defined; otherwise `~/.kunefesmp/`
- **macOS:** `~/Library/Application Support/kunefesmp/`

This directory contains account, profile, resource pack, skin, mod, and shader data. Do not add personal account or configuration files to the repository.

## License

This project is licensed under the [MIT License](LICENSE).
