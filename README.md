# rolecall releases

Builds of **rolecall**, which keeps your AWS sign-in sessions in the system
tray and on the command line. This repository holds the releases and this
guide; installed copies of rolecall check here for updates.

## What rolecall does

rolecall is a tray app and command-line tool for people who work in many AWS
accounts. It reads your `~/.aws/config`, and shows every console sign-in
profile (`aws login`) and IAM Identity Center (SSO) session with its state.
With one click, it signs you in, checks who you are signed in as, or signs you
out.

- **See every session at a glance:** signed in, expired, or signed in as the
  wrong identity (for example root, because the browser reused a root console
  session).
- **Pin identities.** Say which account and IAM user a profile must use.
  rolecall rejects any other sign-in and logs it out again.
- **One login per account in your password manager.** rolecall tags the
  sign-in URL with the account ID, so your password manager offers the
  matching login instead of every AWS login you have.
- **Manage profiles** in the app: add, edit and delete console sign-in
  profiles, SSO sessions and SSO profiles. rolecall signs a profile out before
  it deletes or changes it, and keeps a backup of every change.
- **Dev containers:** `rolecall login` in a dev container asks the tray app on
  the host to sign in.

rolecall needs the [AWS CLI v2.32 or later](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html),
because it uses `aws login`.

## Which file to download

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
| `rolecall-cli-linux-amd64`, `rolecall-cli-linux-arm64` | The command line only, for dev containers |
| `rolecall-browser-extension.zip` | The browser extension, for Chrome, Edge, Brave and other Chromium browsers |
| `SHA256SUMS` | Every file's checksum |

The other files (`.zsync`, the macOS `.zip` and the loose Windows `.exe` files)
are what installed copies download when they update; you don't need them.

## Install on Linux: AppImage (recommended)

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

## Install on Linux: plain program (`.tar.gz`)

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

## Install on macOS

1. Open `rolecall-macos-universal.dmg` and drag **rolecall** onto
   **Applications**. It is signed and notarized, so it opens without warnings.
2. Start rolecall from Applications. It appears in the menu bar.
3. For the command line, choose **Settings → Command line → Install command**.
   It links `/usr/local/bin/rolecall` to the app, and macOS may ask for your
   password.
4. Optionally turn on **Settings → Start at login**. If you move rolecall.app
   later, turn it off and on again so it starts the moved copy.

It updates itself from here.

## Install on Windows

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

Install the extension in each browser profile that your sign-ins open in. It
does two things on AWS sign-in pages:

- It keeps rolecall's account tag on the page's URL. AWS drops the tag as you
  move between sign-in pages, and without the tag your password manager
  offers every AWS login you have.
- It shows a bar at the top of the page that says which sign-in the page is
  for and who asked for it: the rolecall app, a command on this computer, or a
  dev container. A page that an agent or a script opened while you weren't
  watching then says what it is.

To install it:

1. In rolecall, choose **Settings → Browser extension → Set up extension…**,
   or run `rolecall extension`. rolecall writes the extension to a folder,
   shows the folder, and registers itself with Chrome, Chromium, Edge and
   Brave so that the extension can ask it about sign-ins.
2. In the browser, open `chrome://extensions` (in Edge, `edge://extensions`),
   and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder from step 1.
4. Do steps 2 and 3 again in each browser profile that sign-ins open in.

On macOS, the folder is in your Library folder, which the **Load unpacked**
picker does not show. Run `rolecall extension ~/rolecall-browser-extension` in
Terminal, and choose that folder in your home folder instead.

The extension doesn't update itself. After a rolecall update, set it up again
from the app (or run the same `rolecall extension` command again). Then click
the extension's reload button on the extensions page, and reload open AWS
sign-in pages.

The download `rolecall-browser-extension.zip` holds the same extension. If you
load it from there, still run the setup in step 1 once, because the bar needs
rolecall registered with the browser. The bar does not work in Flatpak
browsers, whose sandbox can't start rolecall, or on Windows yet.

## Password manager setup

rolecall opens each sign-in page with `#bw-iam-<account id>` on the URL. A
password-manager rule that matches the tag offers only the right login.

| Password manager | Works? | What to set on each AWS login |
|---|---|---|
| **Bitwarden** | Yes | URI with match detection **Regular expression**: `^https://([a-z0-9-]+\.)?signin\.aws\.amazon\.com/.*bw-iam-123456789012` (root logins: `bw-root-`) |
| Proton Pass | Probably (untested) | A regex URL rule as for Bitwarden, with the default domain match removed |
| KeePassXC | Not yet | It needs the tag in the URL path |
| 1Password, Dashlane, NordPass, RoboForm, Keeper, LastPass | Not yet | They match by host only, so they can't tell AWS logins apart by URL |

Use your account ID in place of `123456789012`. If you use another tag scheme,
turn off **Settings → Tag sign-in URLs for my password manager**.

## Your AWS config

rolecall works with a plain `~/.aws/config`. A comment directly above a
console sign-in profile tells it what to expect:

```ini
# Acme production - account 123456789012, IAM user jane-admin
[profile acme-prod]
region = us-east-1
```

- `account 123456789012`: the account that this profile must sign in to. The
  password-manager tag uses it too. Without it, rolecall uses the account in
  `login_session`, but `aws login` rewrites that line after every sign-in, so
  the comment is safer.
- `IAM user NAME` (optional, recommended): pins the identity. If a sign-in
  comes back as anyone else, rolecall logs that session out again and tells
  you.

The app writes this comment for you when you add or edit a profile. Profiles
that use `sso_session` are grouped under their SSO session. rolecall does not
touch profiles with static keys, `role_arn`, `credential_process` and the like.

## When a session ends

A signed-in session shows when it ends: "expires in about 4.5 hours", and
"expires in 48 minutes" in its last hour.

- **Console sign-in:** AWS ends the session at most 12 hours after you sign
  in, and rolecall counts from your sign-in. If your account ends sessions
  sooner, enter the shorter length in the profile's Edit form (**Session length
  (hours)**).
- **SSO session:** the length is the session duration of the AWS access
  portal, set in IAM Identity Center (8 hours unless your organization changed
  it). AWS has no way to read it, so rolecall shows only "signed in" until you
  enter the length in the session's Edit form. It counts from a sign-in that
  rolecall saw: its own, or an `aws sso login` while the tray app ran. A
  later sign-in joins the same session, so rolecall keeps the first sign-in
  time until that session can have ended: after the length you entered, or
  after 8 hours when you entered none.

While the tray app runs, it also asks AWS about every signed-in session, every
15 minutes by default (**Settings → Sign-in → Check signed-in sessions with
AWS every**). A session that AWS ended early then shows as expired, and one
that signed in as someone else shows as a wrong identity.

To renew a session before it ends, choose **Log in again** in its menu:

- A console sign-in profile gets a new session, which lasts the full length
  again. You do not have to sign out first.
- An SSO session keeps its end. The new sign-in joins the session that the
  browser has with the AWS access portal, and signing out in rolecall does not
  end that session. The browser shows "Your credentials have been shared
  successfully" and does not ask for your password.

To renew an SSO session, choose **Renew…** in its menu:

1. A dialog explains the steps. Choose **Open the portal**. rolecall opens the
   AWS access portal in the session's browser profile.
2. In the portal, choose **Sign out**.
3. Go back to rolecall and choose **Sign in**. The sign-in page asks for your
   password, and the new session lasts the full length.

## Groups

A group signs in several sessions at once, for example all your clients at
the start of the day.

1. In the rolecall window, choose **Add → Group of sessions…**.
2. Give the group a name, check its sessions, and choose **Save**.
3. To sign in, choose **Log in** on the group, at the top of the window, or
   **Log in to group GROUP** in the tray menu.

rolecall then asks AWS about all the sessions of the group at the same time:

- A session that AWS confirms stays as it is.
- A session that is signed out, expired, or signed in as another user gets a
  sign-in page, in its own browser and browser profile. Finish each page in
  the browser.
- A console sign-in profile that ends within an hour also gets a sign-in page.
  Its new session lasts the full length again.
- For an SSO session that ends within an hour, rolecall shows the **Renew…**
  dialog that "When a session ends" describes, because only you can end its
  session with the AWS access portal.
- A session that is busy with a sign-in, a check or a sign-out stays as it is.

A notification says what rolecall did with each session. The group's row shows
how many of its sessions are signed in, with a check mark on each of them. Its
button is **Log in** when a session needs a sign-in, **Renew** when one ends
within an hour, and **Check** when all are signed in. **Check** only asks AWS
about the sessions, and opens no sign-in page.

To change a group, open its menu and choose **Edit…** or **Delete…**. You can
also add one session from its menu: **Groups → Add to GROUP**. When you delete
a group, its sessions do not change.

## Sign-in browser

A sign-in page opens in your default browser, in its last-used profile. If you
keep each client in its own browser profile, choose the browser and browser
profile for each console profile and SSO session in **Settings → Sign-in
browser**, or in the profile's Edit form.

- The list shows the Chrome, Chromium, Edge and Brave installs that have
  profiles.
- If the chosen browser or profile is gone, the page opens in the default
  browser, and rolecall says so.
- On macOS, rolecall needs **Full Disk Access** (System Settings → Privacy &
  Security) to list browser profiles, because macOS doesn't let one app read
  another app's data folder. Without it, Settings says so and has a button
  that opens that list.
- `rolecall browsers` lists the browsers and browser profiles that rolecall
  finds.

## Command line

```
rolecall                              start the tray app (or show its window)
rolecall login [NAME]                 sign in (a menu when NAME is omitted; uses fzf if installed)
rolecall NAME                         same as: rolecall login NAME
rolecall login --group GROUP          sign in to every session of a group that needs it
rolecall groups [--json]              list the groups and their sessions
rolecall list [--json]                list the profiles and SSO sessions with their state
rolecall status [--json]              same as: rolecall list (so is rolecall -l)
rolecall check [NAME|--all] [--json]  ask AWS who you are signed in as
rolecall logout NAME                  end a session
rolecall browsers                     list the browsers and profiles sign-ins can open in
rolecall autostart [on|off]           start the tray app at login (show it if omitted)
rolecall update [--check]             update to the latest release
rolecall extension [DIR]              write the browser extension for "Load unpacked"
rolecall version                      print the version
rolecall help [COMMAND]               this list, or the help of one command
```

`rolecall help COMMAND` gives the options, the output and the exit status of one
command. If a session has the name of a command, sign in to it with
`rolecall login NAME`.

### Sign in to a group

`rolecall login --group "Daily Use"` does what **Log in to group** does in the
tray (see "Groups"). It checks every session of the group with AWS, and opens a
sign-in page for each one that needs it. Then it waits for the sign-ins and
prints a result for each session:

```
$ rolecall login --group "Daily Use"
→ signing in to acme-prod (finish it in your browser)
✓ acme-prod            signed in: arn:aws:iam::123456789012:user/jane-admin
✓ acme-dev             signed in already: arn:aws:iam::444455556666:user/jane-admin
```

- Each sign-in page waits as long as **Settings** says (5 minutes by default).
- For an SSO session that ends within an hour, the command prints how to renew
  it: sign out of the AWS access portal in the browser, then run
  `rolecall login --new-session NAME`. With `--new-session`, rolecall counts the
  session's length from the new sign-in.
- Make and change groups in the rolecall window. `rolecall groups` lists them.

### In scripts and for coding agents

- **Commands that only read:** `list`, `status`, `groups`, `check`, `browsers`,
  `version`, `help` and `update --check`. They never open a browser. `list`,
  `status` and `groups` make no call to AWS, so AWS can have ended a session
  that looks signed in. `check` asks AWS.
- **Commands that need a person:** `login` opens a sign-in page, and a person
  finishes the sign-in. Always give NAME or `--group`, because `rolecall login`
  alone shows a menu.
- **`logout`** ends the session for everything on this computer that uses it,
  and for the dev containers that share its `~/.aws`.
- **Exit status:** 0 success, 1 failure. The message of a failure is on
  standard error. `rolecall login` also ends with 2 when no tray app runs on
  the host of a dev container, and with 130 when the menu is canceled.
  `check` ends with 1 when AWS did not confirm a session, and `login --group`
  when a session is not signed in at the end.

`--json` prints an array on standard output, and nothing else there:

| Command | Fields of each entry |
|---|---|
| `list --json`, `status --json` | `kind` (`login`: console sign-in profile, `sso`: SSO session), `name`, `state`, `sessionEnds` (when the session ends, if rolecall can tell), `expires` (when the cached credentials expire; the AWS CLI renews them, so the session goes on), `account`, `profiles` (of an SSO session), `warnings` |
| `check --json` | `kind`, `name`, `ok`, `arn`, `error` |
| `groups --json` | `name`, `sessions` (entries as in `list --json`), `missing` (sessions that the AWS config no longer has) |
| `login --group GROUP --json` | `kind`, `name`, `result`, `arn`, `sessionEnds`, `error` |

- `state` is `active`, `renewable` (the AWS CLI renews it on the next use),
  `expired`, `signed-out`, `wrong-identity` or `unknown`.
- `result` is `already-signed-in`, `signed-in`, `renewed`, `ends-soon` (signed
  in, but the SSO session ends within an hour) or `failed`.
- An empty field can be left out. `login --group --json` prints its progress on
  standard error.

## In a dev container

A container can't open the host's browser. So in a container,
`rolecall login NAME` asks the tray app on the host to sign in, and waits until
the sign-in ends:

```
$ rolecall login acme-prod
→ rolecall on the host is signing in to acme-prod (finish it in the browser there)
arn:aws:iam::123456789012:user/jane-admin
```

1. Install `rolecall-cli-linux-amd64` or `rolecall-cli-linux-arm64` in the
   container as `rolecall`. It is a static program with no tray app.
2. Keep the tray app running on the host.

The container and the host exchange small request and reply files in
`~/.aws/rolecall/requests`. Dev containers share the host's `~/.aws`, so this
needs no setup. It works on a Linux host and on a Mac (Colima, Docker Desktop
and the like). On a Linux host, the container's user needs the host user's
UID, as dev containers normally have.

The exit status is 0 when the sign-in worked, 1 when it failed (the message
says why), and 2 when no tray app runs on the host.

`login --group`, `login --new-session` and `groups` work only on the host,
because the host's tray app keeps the groups and the start of SSO sessions.

## If something goes wrong

- **A sign-in page is slow to open.** **Settings → Recent sign-ins** shows how
  long the last 5 sign-ins took, from your click to the sign-in page. The
  steps are the start in rolecall, the AWS command (until it asked rolecall to
  open the page), rolecall's work on the page, the browser command, the
  browser's start (until it began to load the page), and the page load. The
  last two steps and the total need the browser extension, version 1.4.0 or
  later. The line also says how rolecall opened the page, and the last line
  shows which `aws` ran. Send those lines with your report.
- **AWS shows "400 Bad Request".** The AWS sign-in page can offer a console
  session that the browser profile already has. Choosing it usually works,
  but on one Mac it gave this error. Sign in again with your user name and
  password instead. If the sign-in in rolecall still waits, choose **Copy
  sign-in link** on it, and open the link in a private window.
- **rolecall says the browser signed in as another user.** The browser profile
  that opened is signed in to another AWS account. Choose the right browser
  profile in **Settings → Sign-in browser**, or sign out of AWS in that
  browser profile. Then sign in again.
- **No bar on an AWS sign-in page.** Reload the page. If the bar is still
  missing, run the extension setup again (see Browser extension), and click
  the extension's reload button on the extensions page.
- **No tray icon on Linux.** See the note about the StatusNotifierItem host
  under the AppImage install.

## Report a problem

Open an issue in [this repository's issues](https://github.com/intercarve/rolecall-releases/issues),
or choose **About → Report an issue** in rolecall. Give:

- the version and system from rolecall's About page;
- what you did, what you expected, and what happened, with the exact message;
- for a slow sign-in, the lines from **Settings → Recent sign-ins**.

Issues are public. Before you post, replace account IDs, user names, profile
names and email addresses with placeholders, because anyone can read them.

## Checking a download

`SHA256SUMS` lists every file's checksum. With it and the file in the same
folder:

```sh
sha256sum -c --ignore-missing SHA256SUMS        # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS    # macOS
```

On Windows: `Get-FileHash rolecall-windows-amd64.zip` in PowerShell, then
compare it with the line in `SHA256SUMS`.
