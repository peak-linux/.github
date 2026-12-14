# Contributing

Open an issue before a large change, so that we agree on the approach first:
Peak Linux stays small on purpose.

## Testing

```sh
./build -f                          # iso: quick ISO build into out/
./run out/peaklinux-<date>.iso      # iso: boot it in QEMU
makepkg -si                         # keyring, mkinitcpio-erofs: build and install
```

## Rules

- Shell scripts start with `set -euo pipefail` and pass ShellCheck.
- Commit messages start with `feat:`, `fix:`, `docs:` or `chore:`.
