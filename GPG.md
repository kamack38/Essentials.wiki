# Key

## Create

```bash
gpg --full-generate-key
```

## Export

### Public key

```bash
gpg -k
gpg --output PublickKey.key --armor --export $KEY_ID
```

### Private key

```bash
gpg -K
gpg --output Secret.key --armor --export-secret-keys $KEY_ID

# Or subkeys
gpg --output Secret-Subkeys.key --armor --export-secret-subkeys $KEY_ID
```

## Import

```bash
gpg --import ./private.key
```

Remember to delete the `private.key` file to not expose the key.

[Read GitHub documentation about generating a new GPG key for more details](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key).

## Sending a key to a keyserver

```bash
gpg --keyserver keyserver.ubuntu.com --send-keys <key-id>
```

## Export an SSH public key from a GPG key

```bash
gpg --export-ssh-key <key-id>
```

# Smartcard

You can view the whole Yubikey Guide at
[drduh/YubiKey-Guide](https://github.com/drduh/YubiKey-Guide).

## Fetching a public key from a smart card

- Fetching manually:

```bash
gpg --card-edit
gpg> fetch
gpg> quit
```

- Fetching by automatically passing the fetch command (this will read the commands from stdin)

```bash
echo "fetch" | gpg --command-fd=0 --pinentry-mode=loopback --card-edit
```

## Moving a secret key to a smart card

```bash
gpg --expert --edit-key <key-id>
gpg> key 1
gpg> keytocard
# When moving a key remember to chose the correct slot
gpg> key 1
# Do the same for each key (remember to deselect it after moving it to card)
gpg> save
```

## Removing a key from a smartcard

I haven't found a way to remove a key from a smartcard. The only way is to reset it to factory
settings.

```bash
gpg --edit-card
gpg> admin
gpg> factory-reset
```

Yubikey defaults:

- **PIN**: `123456`
- **Admin PIN**: `12345678`

[Useful article](https://gist.github.com/ageis/14adc308087859e199912b4c79c4aaa4)

# SSH

- To use GPG for SSH authentication you have to set the SSH socket. You can add the code below to
  your `.bashrc` file

```bash
export GPG_TTY=$(tty)
export SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket)
gpgconf --launch gpg-agent
gpg-connect-agent updatestartuptty /bye > /dev/null
```

- The ssh public SSH key can be exported using the command below

```bash
gpg --export-ssh-key <key-id>
```
