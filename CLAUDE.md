# Slskd Client — project notes for Claude

Native Android remote control for slskd (Kotlin, Compose, Kyant0 AndroidLiquidGlass). Package `com.linuxkernel44.slskdclient`.
Public repo `LinuxKernel44/slskd-Client`, branch `main`. Chat with David in French, everything in the repo in English (US).

## Layout
- `app/` — the Android app. `data/` (models, `ApiClient` REST, `Hub` SignalR-over-WebSocket, `Profiles`/`Secrets` encrypted
  storage, `Settings`, `Graph` singleton), `service/` (notification watcher), `player/` (Media3), `save/` (copy to phone),
  `update/` (GitHub Releases updater), `ui/` (theme, glass components, screens).
- `server/` — `slskd-files` companion (file manager server, stdlib Python, v2). Installed on `lea` as `slskd-files.service`,
  port 15501, ufw rules on `wg-lea-relay` and `tailscale0`. It validates the caller's slskd JWT against slskd itself.
  Reinstall with `sudo server/install.sh` (restarts the service; nothing else needed). `data/FileManager.kt` is the client,
  `ui/screens/FileManagerScreen.kt` the UI (replaces the old read-only Files tab).

## Facts worth knowing
- slskd's API has **no endpoint that returns file content**; hence the companion server. File paths in `/files/{root}/directories/{b64}`
  listings are relative to the listed directory (`fullName` is NOT the root-relative path) — the app builds `a/b/c` itself.
- The web UI source is recoverable from `/opt/slskd/wwwroot/static/js/main.*.js.map` (sourcesContent) — the best API reference.
- Test server: `http://10.0.0.8:15500` (slskd "perso" on lea). The web UI login is `SLSKD_USERNAME`/`SLSKD_PASSWORD` in
  `/etc/slskd-perso.env` (root only). Never write it into the repo.
- Signing: keystore `~/keystores/slskd-client-release.jks` (+ `.PASSWORDS.txt`), referenced by git-ignored `keystore.properties`.
  **Never regenerate the key** (updates must install over previous versions) and never commit it. Back it up.
- Build: JDK 17 (run with `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64`; `local.properties` has `sdk.dir`), `./gradlew --no-daemon`; the host has 10 GB RAM shared with
  many services — stop Gradle/Kotlin daemons afterwards (`./gradlew --stop`).
- Release flow: bump `versionCode`/`versionName` in `app/build.gradle.kts`, `./gradlew :app:assembleRelease`, verify with `apksigner verify`,
  `gh release create vX.Y.Z app/build/outputs/apk/release/app-release.apk#slskd-client-X.Y.Z.apk`. The in-app updater expects an `.apk`
  asset on the latest release and tags named `vX.Y.Z`.

## Session log
- 2026-10-28 — Initial implementation: all screens, companion server installed on lea, signing key created, v1.0.0.
- 2026-10-28 — Replaced the aurora with a Christmas background (firs, snow, string lights) in `Shell.kt` (`AuroraBackground`) and a green/red/gold palette in `Theme.kt`; tested on the S10 (debug build). Released as v1.0.1 (versionCode 2).
- 2026-11-20 — v1.1.0–1.1.2: full file manager (server v2 + `FileManagerScreen`), browse 404 retry + real slskd error text, Options tab explains a 403 (slskd `remote_configuration` was off). Enabled `remote_configuration: true` in `/home/slskdperso/.local/share/slskd/slskd.yml` on lea (backup `~/snapshots/slskd.yml.bak-20261120`); any slskd account can now edit the YAML from the app.
- 2026-12-06 — v1.1.4 (versionCode 8): Social chat no longer shows "Not found (HTTP 404)" for a user with no conversation yet; slskd returns 404 until the first message is sent/received, so `ApiClient.conversation()` now maps 404 to an empty `Conversation`. Not tested on a device (phone not on adb). Also on lea (2026-12-05): slskd-perso DNS inside `slskdns` fixed (directory mount over /run/systemd/resolve, see host context file §5.3) after the app showed "Connection reset" on login.
- 2026-12-06 — v1.1.5 (versionCode 9): System > Logs keeps the title, tabs, Live/Files switch and level filters pinned above the list (they were `item`s inside the LazyColumn and scrolled off because the live view auto-scrolls to the last line). Live view now follows new lines only while at the bottom; scrolling up pauses it. Single log file view has a fixed top bar. Compile-checked, not tested on a device.
