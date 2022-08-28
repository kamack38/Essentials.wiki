# Linux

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
