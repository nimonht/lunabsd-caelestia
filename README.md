# lunabsd-caelestia

Builds the [Caelestia](https://github.com/caelestia-dots) shell and CLI from
source on FreeBSD, for LunaBSD's Hyprland desktop. Caelestia targets Linux
Linux; nothing in FreeBSD ports packages it, and a few of its pieces need
Linux. `build.sh` builds everything and bridges the gaps (see its header):
`libsensors-shim/` gives the lm-sensors API from FreeBSD's sysctls.

It is the `caelestia/` of the LunaBSD tree (put together by
[lunabsd-setup](https://github.com/nimonht/lunabsd-setup)'s `tools/compose.sh`);
lunabsd-setup's `caelestia` stage runs it (`doas freebsd-setup caelestia` to
rebuild). It never runs on the live ISO.

The scripts here: BSD 2-Clause. Caelestia itself is its authors' work under
its own license and is downloaded from its upstream repositories when built.
