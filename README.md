thanks @vamshi uncle

## rishabh-tools

[rishabh-tools](https://github.com/rishabh-tole/rishabh-tools) is included as a submodule (`rishabh-tools/`).
`mac_config.sh` builds and installs its tools:

- **rishabhwm**: tiling window manager. `rishabhwm-config/` is linked to `~/.config/rishabhwm`.
- **rishabhfc**: drag-and-tap file converter.
- **lock-in**: blurs Messages, YouTube and LinkedIn while lock-in mode is on.

It also builds Vorssaint from source with a Lock In tile in its Dynamic Island, installed as
"Vorssaint (Developer)", so Vorssaint is not in the Brewfile.

Allow rishabhwm and lock-in under System Settings → Privacy & Security → Accessibility after install.

Update to the latest rishabh-tools:

```bash
git submodule update --remote rishabh-tools
./rishabh-tools/rishabhwm/scripts/install.sh
./rishabh-tools/rishabhfc/scripts/install.sh
./rishabh-tools/lock-in/scripts/install.sh
```
