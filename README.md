# kesk-welcome

`kesk-welcome` is a compatibility shim package that exists only to install the renamed `keskos-welcome` package.

## What this is

This repository keeps the older package name alive long enough for upgrades and existing scripts to transition to `keskos-welcome` cleanly.

## Role in KeskOS

Compatibility package.

## Package name

```txt
Package: kesk-welcome
Repo: [keskos]
Architecture: any
```

## What it installs or provides

- Installs no runtime files of its own.
- Depends on `keskos-welcome` so the current first-boot app is installed automatically.

## Commands and launchers

- This package does not install commands or launchers itself; use the commands provided by `keskos-welcome`.

## Config, logs, and state

- This package does not create config files, logs, or systemd units.

## Dependencies

- Runtime dependency: `keskos-welcome`.
- Build with `makepkg -s --noconfirm`.

## Build

```bash
makepkg -s --noconfirm
```

## Packaging notes

- Keep this repo lightweight until older package references disappear from the ecosystem.
- The real implementation lives in `keskos-welcome`.

## Troubleshooting

- If automation still asks for `kesk-welcome`, this shim package is the compatibility bridge.

## Docs website export notes

- Docs site usage is mainly a migration note and rename notice.
