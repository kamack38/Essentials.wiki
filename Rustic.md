# Backup

```bash
rustic backup -P <profile>
```

## Mounting a filedrive

```bash
udisksctl mount -b /dev/sda1
udisksctl unmount -b /dev/sda1
```

## List all files to be backedup

```bash
rustic backup --ls
```

# Info

```bash
rustic snapshots
```

# Restoring

```bash
rustic restore -r <path to repository> <snapshot id>[:path inside repository] <path to restore on disk>
```

> [!NOTE]
> `<snapshot-id>` can be `latest` to use the newest snapshot

# Difference

Shows difference between last two snapshots

```bash
rustic diff latest~1 latest
```

# Links

- [User documentation](https://rustic.cli.rs/docs/)
- [Config specification](https://github.com/rustic-rs/rustic/blob/main/config/README.md)
