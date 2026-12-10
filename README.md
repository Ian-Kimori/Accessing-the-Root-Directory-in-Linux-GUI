# Accessing-the-Root-Directory-in-Linux-GUI

## Universal method (works in almost all file managers)

1. Open your file manager.
2. Press `Ctrl + L` to show the address bar.
3. Type `/` and press Enter.

## Which file manager does your distro use?

| Distribution | Default file manager |
|---|---|
| Ubuntu, Fedora, Debian (GNOME), Pop!_OS, Zorin, Budgie | Files (Nautilus) |
| Linux Mint (Cinnamon) | Nemo |
| Kubuntu, KDE Neon, openSUSE/Fedora KDE, Manjaro KDE | Dolphin |
| Xubuntu, Manjaro XFCE, MX Linux | Thunar |
| Lubuntu, LXQt spins | PCManFM-Qt |
| LXDE | PCManFM |
| Ubuntu MATE, Linux Mint MATE | Caja |
| elementary OS | Files (Pantheon) |

## Opening `/` by file manager

**Files (Nautilus): GNOME, Ubuntu, Fedora, Debian, Pop!_OS, Zorin, Budgie**
1. Open Files.
2. Click **Other Locations** in the left sidebar.
3. Click **Computer**.

**Nemo: Linux Mint Cinnamon**
1. Open Files.
2. Click **File System** in the left sidebar.

**Dolphin: KDE Plasma distros**
1. Open Dolphin.
2. In the left sidebar under **Devices**, click **Root**.

**Thunar: XFCE distros**
1. Open Thunar.
2. Click **File System** in the left sidebar.

**PCManFM / PCManFM-Qt: LXDE, LXQt**
1. Open the file manager.
2. Click **/** or **Root** in the left sidebar. If missing, use `Ctrl + L` and type `/`.

**Caja: MATE**
1. Open Caja.
2. Click **File System** in the left sidebar.

**Files (Pantheon): elementary OS**
1. Open Files.
2. Click **File System** in the left sidebar.

## Editing system files as admin

Normal GUI access to `/` is read-only for system folders. Use one of these to get write access.

**Nautilus (GNOME, Ubuntu, Fedora, Debian, etc.)**
1. Press `Ctrl + L`.
2. Type `admin:///` and press Enter.
3. Enter your password.

If `admin:///` fails, install `gvfs-backends` (Debian/Ubuntu) or the equivalent `gvfs` package for your distro.

**Nemo (Linux Mint)**
1. Navigate to the folder you want.
2. Right-click an empty space.
3. Select **Open as Root**.

**Dolphin (KDE)**
1. Right-click the folder or an empty space.
2. Select **Open as Administrator**. This requires the `kio-admin` package on some distros.
3. Enter your password.

**Thunar (XFCE)**
1. Right-click a folder.
2. Select **Open Folder as Root**.
3. Enter your password.

If it's missing, run `pkexec thunar` from a terminal.

**PCManFM / PCManFM-Qt (LXDE, LXQt)**
1. Open the folder you want.
2. Go to **Tools**, then **Open Current Folder as Root**.

**Caja (MATE)**
1. Right-click an empty space or folder.
2. Select **Open as Administrator**. If missing, install `caja-admin`.

**elementary OS**
1. There is no built-in option.
2. Run `pkexec io.elementary.files` from a terminal instead.

Changes made as root can break your system, so only edit what you need.
