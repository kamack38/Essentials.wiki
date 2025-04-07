# Key

## Create

```bash
gpg --full-generate-key
```

## Restore

- Firstly, create a backup of the GPG key on the old system

```bash
gpg --list-secret-keys
gpg --export-secret-keys <key-id> > ./private.key
```

- Then, on the new system import the exported key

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

- Fetching by automatically passing the fetch command (this will read the
  commands from stdin)

```bash
echo "fetch" | gpg --command-fd=0 --pinentry-mode=loopback --card-edit
```

# SSH

- To use GPG for SSH authentication you have to set the SSH socket. You can add
  the code below to your `.bashrc` file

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
