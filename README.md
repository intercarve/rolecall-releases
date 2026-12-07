# rolecall releases

Builds of **rolecall**, which keeps your AWS sign-in sessions in the system
tray and on the command line. This repository holds only the releases; installed
copies of rolecall check here for updates.

Download from [Releases](https://github.com/intercarve/rolecall-releases/releases).
On Linux, `<arch>` in a file name is `x86_64` or `aarch64` for an AppImage, and
`amd64` or `arm64` for a `.tar.gz`.

| File | For |
| --- | --- |
| `rolecall-linux-<arch>-qt.AppImage` | Linux with KDE Plasma or another Qt desktop (needs Qt 6.10+) |
| `rolecall-linux-<arch>-gtk.AppImage` | Linux with GNOME or another GTK desktop (needs GTK 4 and libadwaita 1.9+) |
| `rolecall-linux-<arch>.AppImage` | Linux, any desktop, including older distros (draws its own widgets) |
| `rolecall-linux-<arch>[-qt\|-gtk].tar.gz` | The same three Linux builds as a plain program, for installing by hand |
| `rolecall-macos-universal.dmg` | macOS 13 or later, Apple silicon or Intel |
| `rolecall-windows-amd64.zip` | Windows 10 or 11 (64-bit) |
| `rolecall-browser-extension.zip` | The browser extension, for Chrome, Edge, Brave and other Chromium browsers |
| `SHA256SUMS` | Every file's checksum |

The other files (`.zsync`, the macOS `.zip` and the loose Windows `.exe` files)
are what installed copies download when they update; you don't need them.

## Linux: AppImage (recommended)

1. Download the AppImage for your desktop and processor (table above). The Qt
   and GTK builds use the toolkit already on your system, so they need a
   2026-or-later distro (for example Ubuntu 26.04, Fedora 44 or openSUSE
   Tumbleweed); on anything older, use the plain build.
2. Make it runnable and start it:

   ```sh
   chmod +x rolecall-linux-x86_64-qt.AppImage
   ./rolecall-linux-x86_64-qt.AppImage
   ```

   If it won't start because FUSE is missing, install your distro's FUSE
   package, or run it with `--appimage-extract-and-run`.
3. In rolecall, choose **Settings → Install**. It copies itself to
   `~/Applications`, adds rolecall to your applications menu and puts the
   `rolecall` command on your PATH (`~/.local/bin`). You can delete the
   downloaded file afterwards.
4. Optionally turn on **Settings → Start at login**.

It updates itself from here, staying on the build you chose (AppImageUpdate
works too).

The tray icon needs a StatusNotifierItem host. KDE, XFCE, Cinnamon, MATE,
Budgie, LXQt and waybar have one; on GNOME install the *AppIndicator and
KStatusNotifierItem Support* extension. Without one, rolecall opens as a normal
window instead.

## Linux: plain program (`.tar.gz`)

Each archive holds one file, `rolecall`. The Qt and GTK ones need the same
system toolkit as their AppImages. It does **not** update itself: download a new
archive to update.

```sh
tar -xzf rolecall-linux-amd64-qt.tar.gz
install -m 755 rolecall ~/.local/bin/rolecall   # or /usr/local/bin with sudo
rolecall                                        # starts the tray app
```

Start at login works from here too (**Settings → Start at login**). There is
no applications menu entry; use the AppImage if you want one.

## macOS

1. Open `rolecall-macos-universal.dmg` and drag **rolecall** onto
   **Applications**. It is signed and notarized, so it opens without warnings.
2. Start rolecall from Applications. It appears in the menu bar.
3. For the command line, choose **Settings → Command line → Install command**.
   It links `/usr/local/bin/rolecall` to the app, and macOS may ask for your
   password.
4. Optionally turn on **Settings → Start at login**. If you move rolecall.app
   later, turn it off and on again so it starts the moved copy.

It updates itself from here.

## Windows

1. Unzip `rolecall-windows-amd64.zip` somewhere that stays put, for example
   `%LOCALAPPDATA%\Programs\rolecall`. The `rolecall` folder holds
   `rolecall.exe` (the tray app) and `rolecall-cli.exe` (for terminals).
2. Run `rolecall.exe`. The builds aren't code-signed yet, so Windows may show
   "Windows protected your PC": choose **More info → Run anyway**.
3. For the command line, add that folder to your PATH and use
   `rolecall-cli.exe`, or run it by its full path.
4. Optionally turn on **Settings → Start at login**.

It updates itself from here, both programs together.

## Browser extension

The extension keeps rolecall's account tag on AWS sign-in pages, so your
password manager offers the right login. The easiest way to get it is from the
app: **Settings → Browser extension → Set up extension…** (or run
`rolecall extension`), which writes it to a folder and says where. To use the
download instead:

1. Unzip `rolecall-browser-extension.zip` into a folder you'll keep (the
   browser loads it from there).
2. Open `chrome://extensions` (in Edge, `edge://extensions`) and turn on
   **Developer mode**.
3. Click **Load unpacked** and choose that folder.

It doesn't update itself: after a rolecall update, set it up again from the app
(or unzip the new release over the same folder), then click the extension's
reload button on the extensions page.

## Checking a download

`SHA256SUMS` lists every file's checksum. With it and the file in the same
folder:

```sh
sha256sum -c --ignore-missing SHA256SUMS        # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS    # macOS
```

On Windows: `Get-FileHash rolecall-windows-amd64.zip` in PowerShell, then
compare it with the line in `SHA256SUMS`.
