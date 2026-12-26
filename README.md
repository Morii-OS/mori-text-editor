# Mori Text Editor

The plain-text editor of the Mori desktop, made for quick edits such as a configuration file or a note: tabs, find and replace, encoding detection and syntax highlighting for common languages. It is not meant to replace a code editor.

<img src="screenshots/text-editor.png" alt="Mori Text Editor" width="945">

*Inherited reference capture, not a Mori OS screenshot: the image holds only the application window, with no Cutefish name in it, while the decoration behind it is upstream's. Mori's own captures come once
the Mori session boots - see [screenshots/README.md](screenshots/README.md).*

## Dependencies

cutefish-toolkit, ICU and PCRE2; GoogleTest for the tests.

```shell
sudo apt install cmake libicu-dev libpcre2-dev libgtest-dev
```

## Build

```shell
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
make
```

## Install

```shell
sudo make install
```

## Tests

```shell
cmake -DBUILD_TESTING=ON ..
make
ctest
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/text-editor`](https://github.com/cutefishos/text-editor).

**What stays upstream's name, and why.** The code keeps the names it was written with: `cutefish_*` libraries and CMake targets, `org.cutefish.*` D-Bus services, Debian package names, desktop-entry identifiers. They are the interface other software already uses, so renaming them would break machines rather than make a point. The product name a person sees — the session, the menus, the about box, the ISO — is Mori's.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** This repository is compiled and tested by Mori's own continuous
integration, the reusable workflows in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github), against Mori sources on
every push and pull request.

**Status.** Mori CI builds it and runs its 77 tests on every push and pull request. Mori publishes no download yet - no APT repository, no signing key of its own, no ISO to install from - so the way to use it is to build it from source.

**Contributing.** [How to send a change](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md) - [build guide](https://github.com/Morii-OS/mori-os/blob/main/docs/building.md) - [where to ask](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md)
