# Linux Cheatsheet

- `shred <file>` overwrite some file with random content and delete it

> [!WARNING]
> This does not work on COW filesystems file BTRFS, ZFS and BCacheFS. COW can be
> disabled for a single file using `chattr +C /dir/file`

- `basename/dirname <path>` get the basename/dirname of the path

## Pacman

- `pacman -F <name>` find which package provides a specified binary

## Tricks

- `ctrl+z` suspend current job (make a program run in a background)
- `fg` bring most recently suspended or running background job to foreground

## Pipewire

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
