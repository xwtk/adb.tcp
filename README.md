# Enable ADB accessibility

Enables the ADB menu access in Engineering Mode.

A [NEMESIS](https://github.com/xwtk/hmg_nemesis) package (`id=adb.tcp`) for the Gen5W head unit. Install it from the NEMESIS Package Store.

It uses LivePatch: an empty `com.hkmc.software.engineermode.adb_hide.xml` in place of the stock one, and
`persist.service.adb.tcp.enable=1`, `service.adb.tcp.port=5555` and `ro.adb.secure=0` (adbd restarts). `/system`
is not written. The head unit reboots after install, because PackageManager reads the permission XMLs only at boot.
While this package is installed, NEMESIS Manager's own ADB switch can't turn ADB off. Uninstall the 1.x release
(which edited `/system` in place) before installing 2.x.

## Building

- Package zip: `python3 tools/make_nemesis_package.py <this folder> -o adb.tcp.zip` from the NEMESIS repository.
- CI (`.github/workflows/package.yml`, from [projection-tools](https://github.com/xwtk/projection-tools)) builds and
  checks every pull request and push, and releases a `v<package-version>` tag on `main`.

## History

Moved out of [hmg_nemesis](https://github.com/xwtk/hmg_nemesis) (`NEMESIS Source/packages/adb-tcp`) at commit `738df44`, with its history. Older history
(before the `Sources/` to `NEMESIS Source/` move on 2026-11-15) is in that repository.

## License

AGPL-3.0: see `LICENSE`.
