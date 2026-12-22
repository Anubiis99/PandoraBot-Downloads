# PandoraBot for Windows

Play Pandora in a private Discord voice channel. One host runs the bot on a Windows x64 PC. Everyone else can join from Discord on desktop or mobile.

## [Download PandoraBot 1.6.2 for Windows x64](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/v1.6.2/PandoraBot-1.6.2-Windows-x64.zip)

**Hosts** — Download the Windows ZIP above. Use **Extract All** and open **Setup.html** for the illustrated guide. Launch **Start.cmd** from the extracted folder. Node.js and all playback dependencies are included. No npm or Git installation needed.

**Listeners and DJs** — [Join a session](docs/listeners.md). You only need Discord.

| Discord player | Host extension |
| --- | --- |
| ![Open player and album artwork](docs/images/shared-player.png) | ![Connected Edge or Chrome extension](docs/images/popup.png) |

## First session

1. Create your own Discord application and invite it to a server you manage. Only enter its bot token in your local launcher.
2. Load the included **extension** folder in Edge or Chrome. Allow it in private windows, click PandoraBot and sign in on Pandora.
3. Play a station, click PandoraBot on the private tab and wait for **ON**. Join server voice and select **/pandora** in chat.
4. Share the **Open player** button. Grant playback access with **/access**. Only the host can rate tracks, manage DJs and end voice.

[Illustrated host guide](docs/host.md) · [Listener and DJ guide](docs/listeners.md) · [Latest Windows release](https://github.com/Anubiis99/PandoraBot-Downloads/releases/latest)

**Privacy** — Anyone who can read the chosen chat can see the song, artwork, station and voice channel. The card retains the last song when disconnected. Use a restricted chat. Keep your bot token and Pandora sign-in private.

This repository contains guides and downloadable builds. Use the **Windows x64 ZIP** in Releases. GitHub's automatic source archives only contain the files on this page. Public builds use [manual updates](docs/host.md#update-pandorabot).

PandoraBot is an independent project. Only share audio you have permission to stream.
