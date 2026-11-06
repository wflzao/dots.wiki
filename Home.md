# dots

Ricelin desktop installer for Arch-family systems.

## Requirements

- Arch Linux, EndeavourOS, CachyOS or a close derivative
- Non-root user with `sudo`, `doas` or `pkexec`
- `git`, `curl`, `python3`, `jq`, `systemctl`, `timeout`
- Network access to `github.com` and the AUR
- 1 GiB free under `$HOME`

## Install

```sh
git clone https://github.com/wflzao/dots.git
cd dots
./install.sh --dry-run
./install.sh
```

## Links

- [Install guide](Install)
- [Troubleshooting](Troubleshooting)
- [Source](https://github.com/wflzao/dots)
- [License](https://github.com/wflzao/dots/blob/main/LICENSE)
