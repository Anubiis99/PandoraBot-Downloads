# PandoraBot for Windows

Play Pandora in a private Discord voice channel. One host runs the bot on a Windows x64 PC. Everyone else can join from Discord on desktop or mobile.

## [Download the setup wizard for Windows x64](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/wizard-preview-4/PandoraBot-Wizard-Preview-4-Windows-x64.zip)

**Preview 4 · Based on PandoraBot 1.6.2** · [Wizard guide](docs/wizard.md) · [Release notes](https://github.com/Anubiis99/PandoraBot-Downloads/releases/tag/wizard-preview-4)

When you reach the invitation screen, click **Invite my bot**. Select your server in Discord. Click **Authorize**.

1. Choose **Extract All** and open **PandoraBot.exe** in the extracted folder.
2. Follow the wizard to create or connect your own Discord bot and invite it to one server you manage.
3. Add the extension in Edge or Chrome, sign in on Pandora and start a station. Keep the wizard and Pandora open while you host.

The wizard checks your connections, prepares the invitation and copies the extension folder path. You can save the bot token encrypted for your Windows account. Node.js and playback libraries are bundled.

| Set up your bot | Connect your browser |
| --- | --- |
| ![Animated welcome screen with a moving waveform](docs/images/wizard.gif) | ![Extension setup](docs/images/wizard-browser.png) |

This unsigned preview passed simulated playback tests. Live Discord and Pandora testing is still pending. Stop your existing launcher before starting the preview. To switch back, close the wizard and reopen your previous launcher with its matching extension.

### [Download stable 1.6.2 for Windows x64](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/v1.6.2/PandoraBot-1.6.2-Windows-x64.zip)

The stable build uses the console. Extract the ZIP, open **Setup.html**, then run **Start.cmd**. [Stable host guide](docs/host.md)

**Listeners and DJs** — [Join a session](docs/listeners.md). You only need Discord.

| Discord player | Host extension |
| --- | --- |
| ![Open player and album artwork](docs/images/shared-player.png) | ![Connected Edge or Chrome extension](docs/images/popup.png) |

## First session

1. Create your own Discord application and invite it to a server you manage. Only enter its bot token in your local launcher.
2. Load the included **extension** folder in Edge or Chrome. Allow it in private windows, click PandoraBot and sign in on Pandora.
3. Play a station, click PandoraBot on the private tab and wait for **ON**. Join server voice and select **/pandora** in chat.
4. Share the **Open player** button. Grant playback access with **/access**. Only the host can rate tracks, manage DJs and end voice.

[Wizard guide](docs/wizard.md) · [Stable host guide](docs/host.md) · [Listener and DJ guide](docs/listeners.md) · [Latest stable release](https://github.com/Anubiis99/PandoraBot-Downloads/releases/latest)

**Privacy** — Anyone who can read the chosen chat can see the song, artwork, station and voice channel. The card retains the last song when disconnected. Use a restricted chat. Keep your bot token and Pandora sign-in private.

This repository contains guides and downloadable builds. Use the **Windows x64 ZIP** in Releases. GitHub's automatic source archives only contain the files on this page. Public builds use [manual updates](docs/host.md#update-pandorabot).

PandoraBot is an independent project. Only share audio you have permission to stream.

## What would you like to see next?

If you’re enjoying PandoraBot, I’d love to hear your ideas. I’d be happy to build versions for Apple devices and Linux if there’s interest. Let me know which device and operating system you’d use.

Please refrain from editing the code or adding features yourself. Use the form below to tell me what you’d like me to build or improve.

**[Suggest a feature](https://github.com/Anubiis99/PandoraBot-Downloads/issues/new?template=feature-request.yml)** · [Browse existing suggestions](https://github.com/Anubiis99/PandoraBot-Downloads/issues?q=is%3Aissue+%22%5BIdea%5D%22+in%3Atitle)

Suggestions are public and require a GitHub account. Please keep bot tokens, passwords and private server details out of your post.
