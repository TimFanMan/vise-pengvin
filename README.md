# VISE 1.2.0 for PengVIn

A Linux x86-64 port of [VI Script Extender](https://github.com/letilav0/VISE) for single-player Luau scripts and native VISE plugins. This beta includes Garage v2, Luau phone rendering, sprite counters and fixes for controller input and raw .zmt streaming.

**[Download the Linux package and build source](https://github.com/TimFanMan/vise-pengvin/releases/download/v1.2.0-pengvin.local.1/VISE-1.2.0-PengVIn-Linux.zip)** · [Release notes](https://github.com/TimFanMan/vise-pengvin/releases/tag/v1.2.0-pengvin.local.1) · [Installation and rollback](INSTALL.md)

Tested with PengVIn d5df33fffc8f and game build 1.0.2.1. The prebuilt library requires glibc 2.38 or later and libstdc++ with GLIBCXX_3.4.31.

## Quick start

1. Close the game. Back up saves, mods, hidden files and garage data.
2. Move the old `vise` folder outside `mods`. Copy the complete `vise` folder from the release ZIP into `mods`. Keep `mods/.pengvin` in place.
3. Enable VISE in PengVIn and press Insert in game. Use one VISE loader at a time.

## Reviewing and building

The named release ZIP contains the tested library, the standalone Cargo workspace in `SOURCE/`, vendored dependencies and license notices. GitHub's automatic source downloads contain the patch and documentation. See [INSTALL.md](INSTALL.md) for offline build instructions, test coverage and the differences from the Windows release.

[VISE-1.2.0-PengVIn.patch](VISE-1.2.0-PengVIn.patch) shows the port changes against the isolated VISE workspace extracted from the [PengVIn community catalog](https://git.gtahub.st/pengvin-community/pengvin-community-mods) at `4444d8993e6417bab42e48a10def8c4b630add1c`. The patch was applied to a clean copy and compared with the release source.

## Credits and licensing

Based on [VISE v1.2.0 by letilav0 and contributors](https://github.com/letilav0/VISE/releases/tag/v1.2.0) and the PengVIn community's 1.1.0-pengvin.3 port. The combined distribution includes [GPL-3.0-or-later](COPYING-GPL-3.0.txt) and [MIT](LICENSE-VISE-MIT.txt) components. Additional third-party licenses are included with the release.

SHA-256 for `VISE-1.2.0-PengVIn-Linux.zip`

```text
dece28831f40fda6f04c836b1b273706bdecb78d793df20ade0801c92d70e0cb
```
