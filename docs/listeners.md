# Join PandoraBot

[Project page](../README.md) · [Host guide](host.md)

**All you need is Discord.** The host connects Pandora and runs the bot. You can listen on desktop or mobile without installing the extension, signing in to Pandora or sharing a password.

## Join a session

1. Join the server voice channel where PandoraBot is connected. If the card says **LAST PLAYED**, ask the host to start a session.
2. Find the shared song card in the chat the host used. Press **Open player**, or select `/pandora` in that server’s command picker.
3. The private view shows the song, station and available cover art. **Play**, **Pause**, **Skip** and **Stations** only appear for the host and DJs.

![The live shared Discord card with its blue Open player button](images/shared-player.png)

**Too loud or too quiet?** Open the bot’s profile in the voice channel and adjust its user volume. On desktop, right-click the bot in voice. Your own volume or local mute affects only you. A DJ pressing **Pause** stops playback for everyone.

### Reopen a private view

Your private controls expire after about 14 minutes or when you leave the channel. Rejoin the active channel if necessary and press **Open player** again.

![A private panel after its controls expire](images/reopen.png)

## DJ controls

Ask the host to open **DJs** or `/access` and check the box next to your name. Reopen your player in the same voice channel. The host can revoke access at any time, and ordinary Discord roles don’t grant playback control.

| In the player | In chat | Effect for the room |
| --- | --- | --- |
| **Play** | `/play` | Resume the current station |
| **Pause** | `/pause` | Pause the current track |
| **Skip** | `/skip` | Request the next track, subject to Pandora limits |
| **Stations** | `/list` | Open a private picker of loaded stations |
| **Choose a station** | `/select station:1` | Switch to the number shown in your current list |

![The station dropdown and numbered command in Discord](images/station-picker.png)

Use `/list page:2` for the next 15 stations. Check the number again after a reconnect. If a station is missing, ask the host to open **My Collection → Stations** on Pandora, scroll to load more, and try **Stations** again.

Only the host can rate tracks, manage DJs, disconnect the bot or approve an update.

## If something seems wrong

- **No sound** — Check that you joined the same voice channel, aren’t deafened and haven’t muted the bot locally. If everyone hears silence, ask the host to check **Tab audio**.
- **The command went through as text** — Type `/pan` and pick Discord’s suggestion. The shared **Open player** button also works.
- **The controls disappeared** — Reopen the private player. If playback buttons are still missing, ask the host to verify your DJ access.
- **Skip is disabled** — Pandora may be playing an ad or enforcing a skip limit. Wait for the next track.

Leave the voice channel to stop listening. The host controls when the session ends.
