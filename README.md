# rolecall releases

Builds of **rolecall**, which keeps your AWS sign-in sessions in the system
tray and on the command line. This repository holds only the releases; installed
copies of rolecall check here for updates.

Download from [Releases](https://github.com/intercarve/rolecall-releases/releases):

| File | For |
| --- | --- |
| `rolecall-linux-<arch>-qt.AppImage` | Linux with KDE Plasma or another Qt desktop (needs Qt 6.4+) |
| `rolecall-linux-<arch>-gtk.AppImage` | Linux with GNOME or another GTK desktop (needs GTK 4 and libadwaita 1.9+) |
| `rolecall-linux-<arch>.AppImage` | Linux, any desktop (draws its own widgets) |
| `rolecall-macos-universal.dmg` | macOS (Apple silicon and Intel) |
| `rolecall-windows-amd64.zip` | Windows |
| `rolecall-browser-extension.zip` | The optional browser extension |

`<arch>` is `x86_64` or `aarch64`. On Linux, `chmod +x` the AppImage and run
it; **Settings → Install** adds it to your applications menu. rolecall updates
itself from here, staying on the build you chose.

`SHA256SUMS` in each release lists every file's checksum.
