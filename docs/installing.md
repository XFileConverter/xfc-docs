# Installing

XFileConverter comes as one portable folder: the program, its own Python and the command line
(`xfc-cli`). Converters are modules you add for the formats you need (see [Using it](#using-it)).
It needs no Python or other software on the computer, writes nothing outside its folder, and can
be moved or copied anywhere (a USB stick, another disk). It updates itself.

Supported systems: **Windows** (x86-64; also Windows on Arm, emulated), **macOS** on Apple silicon,
and **Linux** (x86-64 and arm64) with glibc, which every common distribution uses. Alpine and other
musl-based systems aren't supported.

## Install with one command (recommended)

**Linux and macOS**, in a terminal:

```sh
curl -fsSL https://xfileconverter.github.io/xfc-distribution/install.sh | sh
```

**Windows**, in PowerShell:

```powershell
irm https://xfileconverter.github.io/xfc-distribution/install.ps1 | iex
```

The script downloads the folder for your system from the
[latest release](https://github.com/XFileConverter/xfc-distribution/releases/latest), checks its
SHA-256 checksum, unpacks it, starts it once, and asks whether to make `xfc-cli` available in every
terminal:

| | Default folder | "Add to PATH" does |
|---|---|---|
| Linux, macOS | `~/.local/share/xfileconverter` | links `~/.local/bin/xfc-cli` to the folder's `xfc-cli` |
| Windows | `%LOCALAPPDATA%\XFileConverter` | adds the folder to your user `Path` |

That link or `Path` entry is the only thing written outside the folder. If `~/.local/bin` isn't on
your `PATH` yet, the script prints the line to add to your shell's startup file.

Options:

| Linux, macOS (`sh -s -- …`) | Windows | |
|---|---|---|
| `--dir DIR` | `-Dir DIR` or `$env:XFC_DIR` | install into another folder (it must not exist yet) |
| `--no-path` | `-NoPath` or `$env:XFC_NO_PATH = '1'` | don't touch the PATH |
| `--yes` | `-Yes` | don't ask (add to the PATH) |
| `--version v0.1.0` | `-Version v0.1.0` or `$env:XFC_VERSION` | a given release instead of the latest |

```sh
curl -fsSL https://xfileconverter.github.io/xfc-distribution/install.sh | sh -s -- --dir ~/apps/xfc --no-path
```

```powershell
& ([scriptblock]::Create((irm https://xfileconverter.github.io/xfc-distribution/install.ps1))) -Dir D:\Apps\XFileConverter -NoPath
```

The script never overwrites an existing folder. To update an installed folder, use
`xfc-cli modules update` (below).

## Windows installer

If you prefer a setup wizard, download `xfileconverter-setup-windows-x86_64.exe` from the
[latest release](https://github.com/XFileConverter/xfc-distribution/releases/latest) and run it.
It needs no administrator rights and installs for you only:

1. Choose the folder (default `%LOCALAPPDATA%\XFileConverter`). It must be new or empty, because
   uninstalling deletes the whole folder.
2. Choose the modules. The program and the command line are included in the installer; the
   others, such as the image converter `conv.pillow`, are downloaded from the registry.
3. Choose whether to add the folder to your user `Path`.

After copying the files, the installer checks for newer versions and, if there are any, asks
whether to download them. Without an internet connection the installation still finishes with the
included parts; the last page then shows the commands to run later.

The installer is unsigned like the other programs: Windows SmartScreen shows "Windows protected
your PC". Click **More info** → **Run anyway** (see [below](#download-by-hand)).

Uninstall it in **Settings → Apps → Installed apps** (XFileConverter → **Uninstall**). This deletes
the folder and removes its `Path` entry. An installed folder updates itself like any other
(`xfc-cli modules update`); don't move it, or the uninstaller won't find it.

For scripted installations, the installer takes Inno Setup's usual options and its own `/UPDATE`:

```powershell
.\xfileconverter-setup-windows-x86_64.exe /VERYSILENT /DIR="D:\Apps\XFileConverter" /COMPONENTS=base,m_conv_pillow /TASKS=addpath /UPDATE=yes
```

`/UPDATE=ask` (the default), `yes` or `no` decides about newer versions. The exit code is `0`, or
`100` when the installation finished but an update or a module couldn't be downloaded.

## Download by hand

Download the file for your system from the
[latest release](https://github.com/XFileConverter/xfc-distribution/releases/latest)
(`xfileconverter-windows-x86_64.zip`, `xfileconverter-macos-aarch64.tar.gz`,
`xfileconverter-linux-x86_64.tar.gz` or `xfileconverter-linux-aarch64.tar.gz`), optionally compare
its checksum with `SHA256SUMS`, and unpack it anywhere. The folder `XFileConverter` inside is
complete; start `xfc-cli` (Windows: `xfc-cli.exe`) in it.

XFileConverter's programs are **not code-signed**: signing needs paid certificates or identity
checks. Files downloaded with a browser get a "downloaded from the internet" mark, and the system
warns about unsigned programs that carry it. The install scripts download without that mark, so they
show no warning. After a manual download:

- **Windows:** before unpacking, right-click the `.zip` → **Properties** → tick **Unblock** → **OK**.
  Otherwise, at the first start, SmartScreen shows "Windows protected your PC": click
  **More info** → **Run anyway**.
- **macOS:** before the first start, remove the mark from the whole folder in Terminal:

    ```sh
    xattr -dr com.apple.quarantine ~/Downloads/XFileConverter
    ```

    Otherwise macOS refuses to open the programs inside ("can't be opened" or "not verified");
    allowing them one by one in **System Settings → Privacy & Security** works too, but the
    folder holds many of them.

Some antivirus programs and Windows **Smart App Control** (on new Windows 11 installations) may
block unsigned programs, including the bundled Python. If that happens, allow the folder in the
antivirus program; Smart App Control can only be switched off as a whole.

## Using it

A new installation has no converters yet. Find and install the ones for your formats:

```sh
xfc-cli modules search image              # modules in the registry (by name, description, tag)
xfc-cli modules install conv.pillow       # common images: PNG, JPEG, WebP, GIF, BMP, TIFF
```

Or just try a conversion: when no installed module can do it, `xfc-cli` names the registry module
that can and the command that installs it. Then:

```sh
xfc-cli convert picture.png -t webp       # → picture.webp
xfc-cli formats                           # what it can read and write
xfc-cli --help
```

The [module registry](https://xfileconverter.github.io/xfc-registry/) lists every module and which
one converts X to Y.

On Windows without the `Path` entry, start it as `& "$env:LOCALAPPDATA\XFileConverter\xfc-cli.exe"`.

## Updates

`xfc-cli modules check` lists updates and `xfc-cli modules update` installs them: the modules, and
also the folder's own parts, uv, the Python runtime (a newer patch version, such as 3.13.x) and the
Windows launcher. The CLI also checks once a day in the background and prints one line when
something is new; nothing is installed without you. See [Managing modules](modules.md).

## Moving the folder

Move or rename the folder whenever no conversion is running. The next start notices the new place
and fixes what depends on it. After a move, update the `~/.local/bin/xfc-cli` link or the `Path`
entry if you use one (or run the install script's PATH step by hand:
`ln -sfn NEW/xfc-cli ~/.local/bin/xfc-cli`).

## Uninstalling

Installed with the [Windows installer](#windows-installer): uninstall it in **Settings → Apps**.
Otherwise:

1. Delete the folder (the default is `~/.local/share/xfileconverter` or
   `%LOCALAPPDATA%\XFileConverter`). Settings and module data are inside it.
2. If the installer added it to the PATH:
    - Linux, macOS: `rm ~/.local/bin/xfc-cli`.
    - Windows: **Settings → System → About → Advanced system settings → Environment Variables**,
      select `Path` under *User variables* → **Edit**, and remove the folder's line.

Nothing else is left on the computer.
