# lunabsd-caelestia: the Caelestia shell build for FreeBSD

Part of LunaBSD; the project's rules are in lunabsd-setup's CLAUDE.md
(../lunabsd-setup/CLAUDE.md next to this checkout): POSIX sh with tabs,
Linux-only interfaces bridged with shims rather than patched out caller by
caller, never claim it works unless it ran (where: VM or real hardware).

- lunabsd-setup's `stages/caelestia.sh` runs `build.sh` (as root, with
  SHELL_REF/CLI_REF) and installs the dotfiles; `sysup` compares the packages
  it was built against (`/usr/local/share/caelestia-cli/built-against`).
- Downloads are pinned by SHA-256 where a fixed file is fetched.
