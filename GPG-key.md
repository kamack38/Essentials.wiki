# GPG key

## Create

- `gpg --full-generate-key`

## Restore

- On old system, create a backup of a GPG key
  - `gpg --list-secret-keys`
  - `gpg --export-secret-keys {{KEY_ID}} > /tmp/private.key`
- On new system, import the key:
  - `gpg --import /tmp/private.key`
  - Delete the `/tmp/private.key` on both side

[Read GitHub documentation about generating a new GPG key for more details](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key).

## Sending a key to a keyserver

```bash
gpg --keyserver keyserver.ubuntu.com --send-keys KEY_ID
```

## Fetching a public key from a smart card

```bash
gpg --card-edit
gpg> fetch
gpg> quit
```
