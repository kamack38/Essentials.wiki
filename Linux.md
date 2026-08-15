# Linux Cheatsheet

- `shred <file>` overwrite some file with random content and delete it

> [!WARNING]
> This does not work on COW filesystems file BTRFS, ZFS and BCacheFS. COW can be disabled for a
> single file using `chattr +C /dir/file`

- `basename/dirname <path>` get the basename/dirname of the path
- `journalctl -p 3 -xb` show system errors and add e\[x\]planations for current \[b\]oot
- `sudoedit` edit files as a super user using specified `$EDITOR`
- `sudo udevadm control --reload && sudo udevadm trigger` reload udev rules
- `gpg-connect-agent reloadagent /bye` reload gpg-agent
- `rsync -avu --delete "/home/user/from" "/home/user/to"` sync two directories
- `git merge-file merged.txt empty.txt file2.txt` - merge `merged.txt` and `file2.txt`
- `flatpak uninstall --unused` - uninstall unused flatpaks
- `sudo faillock --user <username> --reset` - reset failed login attempts

## Filesystem

- `mount -o remount -a` - remount [a]ll filesystems as defined in `/etc/fstab`

## Archlinux

- `pacman -F <name>` find which package provides a specified binary
- `pacman -Qo <file>` find which package owns a specified file
- `pacman -Ql <name>` list all files installed by a package
- `pacman -Rns (pacman -Qtdq)` clean orphans
- `pacman -Rdd <name>` remove a package without removing packages that require it
- `pacman -Sc` clean cache
- `pacman -Syu --ignore <pkg>` update the system but skip a package
- `makepkg --printsrcinfo > .SRCINFO` generate .SRCINFO for a package

## ffmpeg

### Extract audio from file

```bash
ffmpeg -i input_file -vn -f mp3 output_file
```

### Add soft subtitles to the selected video file

```bash
ffmpeg -i video_file -i subtitles_file -c copy -c:s mov_text -metadata:s:s:1 language=eng output_file
```

## yt-dlp

### Download only audio

```bash
yt-dlp -x --audio-format mp3
```

## Snapper

### List configs

```bash
snapper list-configs
```

### List snapshots for a config

```bash
sudo snapper -c <config> list
```

### Undo changes

```bash
sudo snapper -v -c root undochange <snapshot id to restore from>..<current snapshot id>
```

> [!TIP]
> Snapper (at least for me) automatically creates a snapshot of the current system with id `0`.

## Tricks

- `ctrl+z` suspend current job (make a program run in a background)
- `fg` bring most recently suspended or running background job to foreground
- `bear -- make` generate `compile_commands.json` from a compile command

## Pipewire

- `cat /proc/asound/cards` list sound cards

### Output to multiple sinks at once

```bash
pactl load-module module-combine-sink
```

And to enable permanently

_~/.config/pipewire/pipewire-pulse.conf_

```conf
context.exec = [
    { path = "pactl"  args = "load-module module-combine-sink" }
]
```

### Restarting sound services

```bash
systemctl --user restart wireplumber pipewire pipewire-pulse
```

## Dolphin

### Fixing file search

```bash
chmod -R 700 ~/.local/share/baloo
balooctl6 disable
balooctl6 purge
balooctl6 enable
touch ~/.local/share/baloo/index
```

### Fixing the "open with" prompt

```bash
sudo pacman -S archlinux-xdg-menu

# Set this globally
XDG_MENU_PREFIX=arch- kbuildsycoca6
```

[Source](https://github.com/prasanthrangan/hyprdots/issues/1406)

## Android app development

The following packages are required:

```
android-sdk jdk17-openjdk android-sdk-platform-tools android-sdk-build-tools android-tools android-sdk-cmdline-tools-latest gradle android-studio android-platform android-emulator
```

If you're still having issues check the permissions on `/opt/android-sdk` and unset custom
`$ANDROID_HOME`

Fixing permissions:

```bash
sudo groupadd android
sudo usermod -a -G android $(whoami)
sudo chown -R root:android /opt/android-sdk
sudo chmod -R g=u /opt/android-sdk
```

### APK decompilation

```bash
paru -S jadx jadx-gui-desktop
```

### Traffic inspection

```bash
paru -S httptoolkit-bin
```

Create an AVD with `Pixel 8` and `Triamisu x86_64 API 33 Android 13.0 (Google APIs)` (worked for me
the best). Then start httptoolkit and follow in-app instructions.

## Gimp

### Make Gimp look more like photoshop

Follow instrcutinons on [Diolinux/PhotoGIMP](https://github.com/Diolinux/PhotoGIMP)

## Markdown

### Converting to PDF using pandoc and Latex

First install the requirements

```bash
pacman -S pandoc-cli texlive-latex texlive-basic texlive-latexrecommended texlive-fontsrecommended
```

And then compile it

```bash
pandoc file.md -o output.pdf
```

## SystemD

### Disable power button

Go to `/etc/systemd/logind.conf` and uncomment:

```
HandlePowerKey=ignore
PowerKeyIgnoreInhibited=yes
```

### Reload manager configuration

```bash
sudo systemctl daemon-reload

# Or to reload user configuration
systemctl --user daemon-reload
```

## GRUB

### Commands

- `reboot`
- `halt` - shutdown

[All commands](https://www.gnu.org/software/grub/manual/legacy/Command_002dline-and-menu-entry-commands.html)

## Networking

### Ignore Automatic DHCP DNS

```bash
nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
```
