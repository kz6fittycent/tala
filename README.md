<h1><img src="assets/icon/tala-512.png" alt="" width="40" height="40" align="top"> Tala</h1>

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/tala)

[![tala](https://snapcraft.io/tala/badge.svg)](https://snapcraft.io/tala)
[![Snap Builds](https://github.com/kz6fittycent/tala/actions/workflows/snap-builds.yml/badge.svg)](https://github.com/kz6fittycent/tala/actions/workflows/snap-builds.yml)
[![License: AGPL v3 or later](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue.svg)](LICENSE)

Chat, audio calls and video calls for Nextcloud Talk, as a native desktop app
for Linux. Tala (Old Norse "to speak") is an independent project, not affiliated
with or endorsed by Nextcloud GmbH.

Tala is free: no price, no ads. You sign in through your own server's login
page, and Tala keeps its app password in your desktop keyring. It's young, so
please report anything that doesn't work.

![Tala's conversation list and chat](docs/screenshots/main-dark.png)

The people and conversations in these pictures are made up.

## Features

- Chat with replies, reactions, @ mentions, avatars, Markdown, polls, read
  ticks, typing indicators, message search, editing, deleting, file uploads (by
  button or drag and drop, with progress) and image previews
- Audio and video calls, with ringing for incoming calls, speaker and grid
  views (pin someone, hide your own video, choose where people go while a
  screen is shared), names on everyone's video, screen sharing, a
  blurred background or a picture behind you (one of Tala's or your own),
  touch up for your appearance, and noise cancellation that takes keyboards,
  fans and other background noise out of your microphone
- Group conversations: create them, add and remove people, groups and teams,
  choose moderators, rename and describe them
- Online, away and Do not disturb status, yours (on your avatar at the top,
  as on the web) and other people's, when the server's User status app is on
- GIFs: type `/giphy` (or `/gif`) and what you're after, then pick from
  moving previews. Search goes through your server's
  [Giphy integration](https://apps.nextcloud.com/apps/integration_giphy) app,
  which holds the Giphy key and passes the pictures on, so Tala never contacts
  Giphy. GIFs others send play in the chat too
- Drafts kept across restarts
- Invite people with no account using a link or an email invitation (guests join
  in their browser)
- Desktop notifications with a chime, and an unread count on the dock icon
- Runs in the tray and can start at login
- Archive conversations, and optionally hide the archive
- Conversations and invitations from other Nextcloud servers (federation, not
  yet tested against a real one)
- Light, dark and system themes with six accent colors

Calls work with or without Talk's
[High Performance Backend](https://nextcloud-talk.readthedocs.io/en/latest/quick-install/).
Without it, everyone connects directly, which suits small calls.

## Install

Tala is a snap for 64-bit Linux (amd64):

```
sudo snap install tala
```

New versions go to the candidate channel first (`--candidate`) for testing.

The camera and microphone connect on their own. Tala keeps your sign-in in
your keyring through the desktop's secret portal, which needs no permission.
On a desktop without that portal, Tala will say it can't reach your keyring;
then connect this, once:

```
sudo snap connect tala:password-manager-service
```

If files dragged from a USB drive or another disk can't be read, connect this
too:

```
sudo snap connect tala:removable-media
```

## Screenshots

| | |
|---|---|
| ![Light theme](docs/screenshots/main-light.png) | ![Menu](docs/screenshots/menu.png) |
| Light theme | The menu |
| ![Appearance](docs/screenshots/appearance.png) | ![New conversation](docs/screenshots/new-conversation.png) |
| Theme and accent color | Starting a conversation |
| ![Incoming call](docs/screenshots/incoming-call.png) | ![Report a problem](docs/screenshots/report.png) |
| An incoming call | Reporting a problem |
| ![Guest link](docs/screenshots/guest-link.png) | ![New group](docs/screenshots/new-group.png) |
| Inviting someone without an account | Creating a group |
| ![A poll](docs/screenshots/poll.png) | ![Your status](docs/screenshots/status.png) |
| A poll's results | Choosing your status |
| ![One-to-one with status](docs/screenshots/one-to-one.png) | ![GIF search](docs/screenshots/gifs.png) |
| Someone else's status in a one-to-one | Searching for a GIF with `/giphy` |

More in the [wiki](https://github.com/kz6fittycent/tala/wiki).

## Help and reports

- [Wiki](https://github.com/kz6fittycent/tala/wiki): how to use Tala and fix common problems
- **Report a problem…** in the app's menu sends a report with its recent log, with
  no GitHub account needed. Reports become public issues, with your server,
  username and other private details masked, and you can read everything before
  it goes.
- [Issues](https://github.com/kz6fittycent/tala/issues)

## Building from source

You need [Flutter](https://docs.flutter.dev/get-started), plus
`libayatana-appindicator3-dev`, `libsecret-1-dev` and `libpipewire-0.3-dev`.

```
flutter build linux --release --no-tree-shake-icons
```

The flag matters: without it, the release build's trimmed icon font can lose an
icon.

The screenshots come from `tool/make_screenshots.dart`, which draws the real
screens with invented data.

## Support Tala

Tala is free and stays free. A one-time or monthly tip on
[Ko-fi](https://ko-fi.com/kz6fittycent) helps keep it going.

## License

GNU Affero General Public License, version 3 or (at your option) any later
version (AGPL-3.0-or-later). See `LICENSE`.
