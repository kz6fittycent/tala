# Tala

An original Flutter desktop client for Nextcloud Talk, Linux only, shipped as a snap. Tala is Old Norse "to speak". The repo is public: keep private details, status notes and release history out of this file. It holds build, repo and code facts only.

## Principles
- Keep critical dependencies few: pub packages are a last resort, and native code in `linux/runner/` (tray, keyring, file drop) is preferred over young plugins.
- Flutter, Linux only; don't build for Mac or Windows.
- Keep "Nextcloud" out of the name, executable, icon, marketing graphics and domain; factual description is fine if independence is clear.
- The wiki is a separate repo (`tala.wiki.git`); keep it current with features.
- Logging: never add names or message text to `log()`, since `maskReportText` can't recognize them. Search terms sit in request paths, which masking doesn't cover, so searches log only the status.
- References: spreed `docs/internal-signaling.md`, `docs/call.md`, Talk's `openapi-full.json` (some endpoints aren't in the docs); strukturag `docs/standalone-signaling-api-v1.md`; the Android client's `signaling/` and `webrtc/`.

## Building and checking
- `flutter build linux --release --no-tree-shake-icons`. The flag is required: on Flutter 3.47.4 the trimmed icon font lost one used icon per build.
- Builds need `libayatana-appindicator3-dev`, `libsecret-1-dev` and `libpipewire-0.3-dev`. Tests and the analyzer: `flutter test`, `flutter analyze lib test tool`. A single runner file can be compile-checked with `g++ -std=c++17 -c <file> -Ilinux/flutter/ephemeral $(pkg-config --cflags gtk+-3.0)`.
- Snaps build on GitHub only. `tool/get-flutter.sh` pins Flutter by version and commit for the snap and CI.
- `tool/group_check.dart`, `tool/typing_check.dart` and `tool/gif_check.dart` run Tala's real API code against a throwaway Nextcloud container (see their headers). They refuse anything but `http://127.0.0.1`. Never point them at a real account.
- `tool/mesh-check/up.sh` starts a no-HPB server plus Talk's web client under Playwright, for call checks with `tala --call-check` and `TALA_CHECK_*` env. Before audio checks, route libwebrtc to virtual PipeWire nodes (`support.null-audio-sink`, `PULSE_SOURCE`, `PULSE_SINK`).
- `tool/make_screenshots.dart` draws real widgets with invented people into `docs/screenshots/`: `XDG_CONFIG_HOME=$(mktemp -d) flutter test tool/make_screenshots.dart`. Never use real people or conversations. Call scenes paint people in `tool/screenshot_call.dart` around the real `CallLayout` and `CallControls`. The wiki keeps copies in its `images/`.
- Developer modes: `tala --selftest` (camera and mic loopback, no server), `--chat-check` (read-only, logs counts only), `--report-check`, `--keyring-selftest` (private D-Bus session only, or it loads the real account), `--tray-selftest`, `--badge-test`, `--test-chime`, `--test-ringback`, `--crash-test`, `--call-check`. `tool/run-debug.sh` writes `~/.config/tala/crash.txt`.
- Config folder is `~/.config/tala` (or `$XDG_CONFIG_HOME/tala`): `settings.json`, `drafts.json`, `log.txt` (rotates to `log.previous.txt`), `fatal.log`, `pending/` reports.

## Repo and releases
Branch `main`. Prebuilt libwebrtc isn't committed: the plugin's CMake downloads it at the version in `third_party/flutter_webrtc/third_party/libwebrtc_version.ini` and checks `sha256_linux_x64`.

`snap-builds.yml` tests, builds and reviews the snap and keeps it as an artifact. On a push to main (from its tip, ignoring `[skip ci]` commits on top), when the repo variable `TALA_STORE_PUBLISH` is `true` and pubspec's version is newer than the store's, it uploads that same .snap to candidate, opens a call-for-testing issue, then installs the candidate in a clean desktop VM and comments screenshots. `tool/bump_version.sh` bumps the version once per release (x.y.0 to x.y.2, then the next minor). `promote-to-stable.yml` runs on a `/promote` comment from the owner or a collaborator. `security-rebuild.yml` rebuilds stable. `grype.yml` fails on fixable high or critical CVEs. Changes that aren't app code get `[skip ci]`.

Licenses: `LICENSE` holds the AGPL v3 text, then an or-later section and the FFmpeg notice (libwebrtc contains FFmpeg and H.264 code). `tool/make_webrtc_licenses.py` writes `assets/licenses/libwebrtc.txt`, registered in `lib/src/licenses.dart`. When `binary_version` changes, rerun that script, recheck its list, and update the release and FFmpeg revision at the end of `LICENSE` (the revision comes from the release branch's DEPS).

## Snap
`snap/snapcraft.yaml`: core24, `extensions: [gnome]`, Ubuntu 24.04 with clang and Ubuntu's dev packages, the extension's SDK variables cleared. Confinement facts: `unity7` allows the ayatana tray and the dock signal; `audio-playback` has no PipeWire rule, so a snap rings with `paplay`; the dock URI is `application://<instance>_tala.desktop`; start at login writes `$SNAP_USER_DATA/.config/autostart/tala.desktop` through the `autostart:` key. A second launch finds the running copy through an abstract socket (`claim_snap_instance` in `my_application.cc`), because a D-Bus slot needs a store review. The host OS can't be read without `system-observe`, so reports use a `Kernel:` fact.
- Keyring in the snap: libsecret 0.21 (from `gnome-46-2404`) uses its file backend, unlocked through the Secret portal, whenever `SNAP_NAME` is set and `org.freedesktop.portal.Secret` answers; the `password-manager-service` plug is only needed without that portal. The keyring runner reports `secretPortal` with `unavailable` errors, and the keyring screen suggests the plug only when it's false.
- Camera and audio-record auto-connect. `home` and `removable-media` are declared; drag and drop asks for the document portal's targets (`application/vnd.portal.filetransfer`, `application/vnd.portal.files`) before `text/uri-list`, and the attach button uses `GtkFileChooserNative` through `file_selector`.

## Calls
`lib/src/call.dart`, `call_layout.dart`, `call_controls.dart`, `signaling.dart` (HPB), `internal_signaling.dart` (no HPB).
- `third_party/flutter_webrtc` is a patched copy, wired in with `dependency_overrides`; `TALA_PATCHES.md` lists the patches (camera opening off the UI thread, portal screen share, background effects, noise cancellation).
- Join-first: `Call.start` opens media alongside joining, joins with audio and video flags, rings, then publishes when the camera is ready. Flags are set up front because the web client ignores later flag changes for someone it has already seen (`previousUsersInRoom` in spreed's `webrtc.js`). Late publishers rely on the signaling server holding a stream request. If media fails, Tala stays receive-only and corrects the flags with `PUT call/{token}`.
- Mesh (no HPB) follows the web client: the larger session id offers, the waiting side re-offers every 10s, someone with no streams is only ever offered to. Everything arriving before media is ready is held; `freshMeshMessages` keeps each person's newest offer by person and roomType; messages are handled one at a time so a candidate never overtakes its offer. Federated calls need the HPB.
- Views (`_viewMenu` in `main.dart`, `PeopleStage`, `ScreenStage`, `TileFrame`): speaker or grid, screen below, beside or alone, hide own video, pinning. Speaking detection in `Call._measure` from `inbound-rtp` audio energy; `pickSpeaker` moves the focus after 1.5 s of quiet.
- Screen share sending runs the portal ScreenCast session in the plugin and feeds PipeWire frames into `CreateCustomVideoSource` (`lib/src/screen_share.dart`). libwebrtc's own window capture crashed; don't use it.
- Background effects: MediaPipe's landscape selfie segmenter run by Tala's own C++ engine (no inference library), a guided filter for edges, blur or a picture behind the person, touch up on the same mask. `gpu_effects.cc` moves the passes to OpenGL ES 3 when a hardware GPU passes a check against the CPU output. Pictures: `lib/src/backgrounds.dart`; built-ins drawn by `tool/make_backgrounds.py`. Checks: `tool/blur/check_blur.py`.
- Noise cancellation: RNNoise 0.2, unchanged in `third_party/flutter_webrtc/third_party/rnnoise/`, built as a hidden static library, in libwebrtc's capture post-processing hook. Check: `tool/noise/check_noise.py`.
- Incoming calls: `lib/src/incoming_calls.dart` polls notifications every 4s with ETag and confirms with `/call/{token}/notification-state`.
- `flutter_webrtc` caps ICE servers at 8 on desktop (`iceServers` in `nc_api.dart`).

## Chat
`lib/src/chat.dart` (`ChatThread`: long poll, paging, sending, read marker) and `lib/src/chat_view.dart`. Reads never move the read marker: only `chatMarkRead`, only while the app is resumed.
- Uploads go to the capability's folder with `If-None-Match: *`, so nothing is overwritten. `UploadControl` reports progress and cancels.
- Notifications: `chat_alerts.dart`, `desktop_notify.dart` (`notify-send` with a `sound-file` hint).
- `lib/src/markdown.dart` is Tala's own parser, only for messages flagged `markdown: true`; links http and https only through `safeUrl`; unclosed delimiters are remembered so hostile messages don't go quadratic.
- Mentions send `@"id"` (`PickedMentions`, kept with drafts in `DraftStore`, `lib/src/drafts.dart`).
- `lib/src/avatars.dart`: only custom user pictures and raster room pictures; letters otherwise; nothing on disk.
- `lib/src/typing.dart`: typing over signaling, only with capability `typing-privacy` and the user's setting at 0. `TypingSession` joins the room only while the window is focused with that conversation open, because an active room session stops the server's notifications on every device. It has its own cookie jar, and a fresh jar gets a GET before the join.
- `lib/src/giphy.dart`: `/giphy` and `/gif` through the server's `integration_giphy` app, pictures from the app's direct route rebuilt on the signed-in server, `.webp` first, pages cached 10 minutes.
- `lib/src/search.dart`: unified search; a result opens `MessageContextDialog` (`chat/{token}/{id}/context`).
- Polls (`lib/src/polls.dart`), presence (`lib/src/presence.dart`, heartbeat every 5 minutes), file drop (`linux/runner/file_drop.cc`, channel `tala/drop`, `lib/src/file_drop.dart`), emoji picker (`lib/src/emoji_picker.dart`).

## Conversations
`lib/src/groups.dart` (`MembersDialog`; removals and moderator DELETEs take `attendeeId` in the query), `lib/src/guest_link.dart` (roomType 3, Turn off link, Delete for everyone always confirmed). Archive uses `archived-conversations-v2`. Federated conversations are proxied by the local server: read-only member lists, no attachments, calls only with the HPB. Never run delete or change-server flows on a real account in tests.

## App shell
- Tray: `linux/runner/tray.cc`, libayatana-appindicator, channel `tala/tray`. Closing hides Tala while a tray host is connected, otherwise quits. Tray Quit hangs up a call first. Dock badge via `com.canonical.Unity.LauncherEntry.Update`.
- Keyring: `linux/runner/keyring.cc`, channel `tala/keyring`, no pub package; `lib/src/account_store.dart`. One item "Tala account" holding server, user and app password as JSON.
- Sign-in: Login Flow v2; a 401 is confirmed with `GET cloud/user` before showing `SignInExpiredPage`, to avoid brute-force lockout. Change server revokes the old app password after saving the new one.
- Menu: `lib/src/app_menu.dart`. Colors: `lib/src/app_colors.dart`, default accent `#0082C9`; tests check contrast and keep visible roles off purple.
- Report a problem: `lib/src/report.dart`, `report_view.dart`, through the relay Worker in `relay/bug-report/`; masking covers hosts, URLs, room tokens, username, app password, emails, IPs and home folders. `linux/runner/fatal_signal.cc` notes native crashes in `fatal.log`.
- Icon: `tool/make_icon.py`.
