# AllSafe

A steganography-based password manager inspired by *Mr. Robot* — your credentials are AES-256-GCM encrypted and hidden inside an ordinary PNG image using LSB steganography. To anyone who doesn't know the image is a safe, it looks like a normal picture.

See the [wiki](https://github.com/freakinglord/AllSafe/wiki) for full documentation:

- [How It Works](https://github.com/freakinglord/AllSafe/wiki/How-it-Works) — encryption, key derivation, and steganography details
- [Features](https://github.com/freakinglord/AllSafe/wiki/Features)
- [Usage](https://github.com/freakinglord/AllSafe/wiki/Usage)
- [Project Structure](https://github.com/freakinglord/AllSafe/wiki/Project-Structure)
- [Customization](https://github.com/freakinglord/AllSafe/wiki/Customization) — color scheme
- [Dependencies](https://github.com/freakinglord/AllSafe/wiki/Dependencies)
- [Supported Platforms](https://github.com/freakinglord/AllSafe/wiki/Supported-Platforms)

> **Note:** The name's a nod to Gideon's company from *Mr. Robot*. Let's hope this safe holds up better than his did.

---

## Getting started

### Prerequisites

#### All platforms

- [Flutter SDK](https://docs.flutter.dev/get-started/install) ≥ 3.3.4 — follow the official install guide for your OS
- [Dart SDK](https://dart.dev/get-dart) ≥ 3.3.4 — bundled with Flutter, no separate install needed
- [Git](https://git-scm.com/downloads)

#### Linux

- **Clang / CMake / Ninja** — required by the Flutter Linux toolchain:
  ```bash
  sudo apt-get install clang cmake ninja-build
  ```
- **GTK 3 development libraries** — used by the file picker and Flutter's window system:
  ```bash
  sudo apt-get install libgtk-3-dev pkg-config liblzma-dev
  ```
- **xdg-desktop-portal** — enables the native file open/save dialog at runtime:
  ```bash
  sudo apt-get install xdg-desktop-portal
  ```
  On GNOME you also need `xdg-desktop-portal-gnome`; on KDE, `xdg-desktop-portal-kde`.
- Verify your setup: `flutter doctor -v`

#### macOS

- [Xcode](https://developer.apple.com/xcode/) ≥ 14 (install from the Mac App Store)
- Xcode command-line tools:
  ```bash
  xcode-select --install
  ```
- [CocoaPods](https://cocoapods.org/) — required for Flutter plugin dependencies:
  ```bash
  sudo gem install cocoapods
  ```
- Verify your setup: `flutter doctor -v`

> **Note:** Try running in VSCode if unable to run flutter in terminal and verified that it is installed.

#### Windows

- [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **Desktop development with C++** workload selected during installation
- Verify your setup: `flutter doctor -v`

### Clone and run

```bash
git clone https://github.com/freakinglord/AllSafe.git
cd AllSafe
flutter pub get
flutter run -d linux     # or -d macos / -d windows
```

### Run on iOS Simulator

```bash
open -a Simulator        # launch the simulator if not already open
flutter devices          # list available devices
flutter run -d "iPhone 16"  # replace with your device name from the list above
```

### Build a release binary

```bash
# Linux
flutter build linux

# macOS
flutter build macos
```

---

## To Do

See [To-Do](https://github.com/freakinglord/AllSafe/wiki/todo).
