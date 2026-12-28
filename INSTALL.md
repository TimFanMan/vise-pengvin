# VISE 1.2.0 for PengVIn

**Linux x86-64 • 1.2.0-pengvin.local.1 • Beta • Single-player**

This port brings letilav0's VI Script Extender 1.2.0 to the PengVIn native mod host. It runs Luau scripts and native VISE plugins, and includes the VISE Menu. It was tested on game build 1.0.2.1 with PengVIn d5df33fffc8f. The binary requires glibc 2.38 or newer and a libstdc++ providing GLIBCXX_3.4.31. Other versions and mod combinations may behave differently.

## Installing or updating

1. Close the game and wait for any mod downloads to finish. Back up your entire mods and saves folders. Include hidden files, custom scripts, plugins, configuration and garage data. The default Linux data folder is `~/.local/share/PengVIn`.
2. Extract this ZIP to a temporary directory. To verify the contents there, run `sha256sum -c SHA256SUMS`. Compare the ZIP's SHA-256 with the release page before using it.
3. Move the previous `mods/vise` folder outside the mods folder. Keep the adjacent `mods/.pengvin` directory in place. Copy the complete new `vise` directory, including its hidden file, into `mods`. You should now have `mods/vise/mod.toml` and `mods/vise/libvise.so`. Keep SOURCE and LICENSES outside the mods directory.
4. If you kept personal plugins or scripts inside the previous VISE folder, check their compatibility and bring them over separately. Keep your existing PengVIn configuration. Avoid running an additional preload-based VISE loader.
5. Enable VISE in PengVIn. Open a backed-up save and check your mods. Press Insert or RB + D-pad Left for the VISE Menu. Change conflicting shortcuts in PengVIn under Mods → VISE → Hotkeys.

This is a manual installation. Its marker distinguishes the port from the PengVIn catalog build so a catalog refresh will not downgrade it. To return to catalog updates, move this folder outside mods with the game closed, then install the desired catalog version. Read `vise/README.md` for scripts, configuration and optional debugging features. The host requests network permission for its optional loopback tools and update reminder.

## Rolling back

Close the game. Move the new `vise` directory out of mods and restore the old directory. Keep a copy of any newer persistent data before changing it. Garage v2 writes additional state to `vise-menu-garage.json`. Keep a pre-upgrade copy for the older version. Restore only the data you intend to revert. Replacing your entire saves folder can erase later progress.

## Changes and limits

- VISE ABI 1.11, Garage v2 and vehicle factory state, menu input locking, new phone frame and sprite budget functions for Luau, vehicle shop updates, raw .zmt handling and Turkish locale updates.
- Preserves PengVIn's native overlay, settings, controller integration, save provider, VFS and animation extension. The additional Windows settings callbacks return VISE_ERR_NOT_SUPPORTED. PengVIn retains its gradient backdrop. Windows driver, HID, texture and frame-generation changes are excluded.
- Two short in-game checks loaded eight mods with Load Where Saved and exited cleanly. A temporary Luau script checked sprite limits and duplicate phone frames. The workspace passed 173 tests. Additional checks covered saved entities, rasterization, 1,188 VFS checks and 28 Load Where Saved cases. These tests do not cover every menu operation, prolonged gameplay or every third-party plugin.

## Building from the included source

Use a Linux x86-64 system with Rust 1.100.1 and Cargo, a C++20-capable GNU toolchain, binutils, and standard Linux development headers. The Rust dependencies are vendored, so Cargo can build offline after you install the toolchain. Keep the hidden SOURCE/.cargo directory.

```sh
cd SOURCE
JOBS=8 bash build-release.sh
cargo test --release --locked --offline
strip --strip-unneeded -o ../vise/libvise.so target/release/libvise.so
```

Some tests open loopback sockets. The final command replaces the extracted binary with your own build. Keep the runtime files together, including `vise/scripts/lib/ui_kit_atlas.png`. Compiler versions, Git revision strings, paths and build IDs may change binary hashes.

## Source and licenses

- [VISE v1.2.0](https://github.com/letilav0/VISE/releases/tag/v1.2.0) by letilav0 and contributors, revision `bfa75e3b29f73e7f7b43ed05271ce52b6970d03d`. MIT license.
- [PengVIn community mods](https://git.gtahub.st/pengvin-community/pengvin-community-mods), based on VISE 1.1.0-pengvin.3 at `4444d8993e6417bab42e48a10def8c4b630add1c`. This modified distribution combines GPL-3.0-or-later and MIT code. Changes for the 1.2.0 port are described above. Build dated December 27, 2026.
- PengVIn SDK, Luau, Lua, ViceHook, Dear ImGui, fonts and Rust dependencies retain their respective licenses. See LICENSES, the source directories and SOURCE/vendor. Source for the port and its build scripts is supplied under SOURCE. The software comes without warranty.
