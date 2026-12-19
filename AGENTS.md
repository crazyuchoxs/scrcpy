# AGENTS.md

## Project shape (two build systems)

- Two parts: `app/` is the **client** (C11, SDL3 + FFmpeg), built with **Meson** (`meson.build`, `app/meson.build`); `server/` is the **Android server** (Java, runs on the device as `shell` via `app_process`), built with **Gradle**.
- Gradle only includes `:server` (`settings.gradle`); `app/` is NOT a Gradle module. Do not try to build the client with Gradle.
- The client pushes the server (an unsigned APK copied as `scrcpy-server`) to the device and starts it. Client and server must be **exactly the same version** — the wire protocol has no compatibility across versions.
- Entry points: `app/src/main.c` → `app/src/scrcpy.c` (normal) or `app/src/usb/scrcpy_otg.c` (OTG); server: `com.genymobile.scrcpy.Server`.

## Developer commands (verified against the scripts)

- Client build: `meson setup x --buildtype=release --strip -Db_lto=true` then `ninja -Cx`. **Never run `ninja` as root**: the Meson server target skips Gradle under root (`server/scripts/build-wrapper.sh`), and Gradle would populate `/root/.gradle`. Only `ninja -Cx install` needs root.
- Run without installing: `./run x [scrcpy options]` (sets `SCRCPY_SERVER_PATH` and `SCRCPY_ICON_DIR`; Meson >= 0.58 also exports these via `meson.add_devenv`).
- No Java/Android SDK needed: `meson setup x -Dprebuilt_server=/path/to/scrcpy-server`. Debug the server: `meson configure x -Dserver_debugger=true`.
- Client unit tests: `release/test_client.sh` — creates `release/work/build-test` with `-Dcompile_server=false -Db_sanitize=address,undefined`, then runs `ninja ... test`. Tests are registered only when `buildtype=debug` (a release build compiles no tests).
- Server unit tests: `release/test_server.sh` — `gradle -p server check`. Checkstyle is wired into `check` but has `ignoreFailures = true` (`config/android-checkstyle.gradle`), so style violations do not fail `check`. CI sets `GRADLE=gradle` to avoid `./gradlew`; scripts honor that variable.
- Full release: `release/release.sh` (the `./release.sh` in `doc/build.md` is stale). Order matters: `test_server` → `test_client` → `build_server` → platform builds → packaging → checksums.

## Conventions and gotchas

- Base contributions on the `dev` branch; `master` is the latest release and the GitHub home page. This checkout is on `master` and has only `master` locally — fetch `dev` before branching.
- Version bumps: `./bump_version X.Y.Z` edits `meson.build`, `server/build.gradle` (`versionCode = major*10000 + minor*100 + patch`), `server/build_without_gradle.sh`, and `app/scrcpy-windows.rc`. Review the diff manually; it does not update docs (e.g. the prebuilt-server hash in `doc/build.md`).
- Server toolchain: JDK 17, Android Gradle plugin 9.5.3, compileSdk 37 (minor 2) / build-tools 37.0.0, minSdk 21, `org.gradle.configuration-cache=true`. Build without Gradle via `server/build_without_gradle.sh` (uses `ANDROID_HOME`).
- Hidden Android framework APIs are accessed only through wrapper classes and AIDL (`server/src/main/aidl/`); `build_without_gradle.sh` compiles "fake" hidden-type sources. Do not call hidden APIs directly.
- The control/device binary protocol is documented only by paired tests on both sides: `app/tests/test_control_msg_serialize.c` ↔ `server/src/test/java/com/genymobile/scrcpy/control/ControlMessageReaderTest.java`, and the corresponding `DeviceMessage` pair. Protocol changes require updating both sides.
- Release/cross builds download dependencies via `app/deps/*.sh` into `app/deps/work/`; scripts `unset PKG_CONFIG_PATH` and use `PKG_CONFIG_LIBDIR` to avoid system libs. Windows ARM64 is built natively on MSYS2 (`release/build_windows.sh arm64`), unlike win32/win64 which are cross-compiled from Linux.
- Deeper context: `doc/develop.md` (architecture and protocol), `doc/build.md` (setup and branches).
