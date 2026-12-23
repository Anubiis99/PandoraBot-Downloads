# PandoraBot for Windows

Stream Pandora in a private voice channel from a Windows x64 PC. [Listeners and DJs](docs/listeners.md) only need Discord.

**[Download the Windows setup wizard](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/wizard-preview-7/PandoraBot-Wizard-Preview-7-Windows-x64.zip)** · [Preview 7 release notes](https://github.com/Anubiis99/PandoraBot-Downloads/releases/tag/wizard-preview-7)

<p align="center">
  <img src="docs/images/wizard.gif" width="370" alt="PandoraBot welcome screen with a moving waveform and the Get started button">
</p>

## Host your first session

You’ll need a Pandora account, Edge or Chrome, and **Manage Server** permission in Discord. The unsigned preview includes Node.js and the playback libraries.

Right-click the ZIP and choose **Extract All**. Use a new folder so older files stay separate. Open **PandoraBot.exe** and click **Get started**. Keep the **app** and **extension** folders beside it.

On **You’re on the air**, leave **Create desktop shortcut** checked and click **Minimize to keep playing**.

**After every restart, check both connections.** Open PandoraBot and click **Start PandoraBot** if you saved your token.

1. **Browser** — Play a station in the private window. Click the PandoraBot extension on that tab. Click **Connect** if shown. Look for **ON**.
2. **Discord** — Join voice and click **Open player** on the bot’s card or run `/pandora`. Look for **LIVE** on the extension.

[Restart checklist](docs/wizard.md#next-session) · [Edge and Chrome settings](docs/wizard.md#3-load-the-browser-extension)

<details>
<summary><strong>Walk me through the wizard</strong></summary>

1. **Create your bot** in the [Discord Developer Portal](https://discord.com/developers/applications). Name it **Pandora Bot**.
2. **Make it private.** Under **Installation**, set **Install Link** to **None** and save. Under **Bot**, turn off **Public Bot** and save again.
3. **Connect Discord.** Copy your bot token from the **Bot** page and paste it only into the wizard. To reuse it on this PC, select **Remember**.
4. **Invite your bot.** Click **Invite my bot**. Select your server in Discord. Click **Authorize**.
5. **Add the extension.** Choose your browser in the wizard and click the button to copy the folder path. Enable **Developer mode**, click **Load unpacked**, and paste the path. Under **Details**, allow InPrivate or Incognito.
6. **Play a station.** Open Pandora from the wizard and sign in on Pandora. Start a station, then click the extension on that tab. Look for **ON**.
7. **Join a voice channel.** In a private server chat, select `/pandora` from Discord’s command list. Keep the wizard and Pandora tab open while hosting.

</details>

[Illustrated guide](docs/wizard.md) · [Troubleshooting](docs/wizard.md#troubleshooting) · [Manual updates](docs/wizard.md#update-pandorabot)

## Inside Discord

Join voice and select `/pandora` in server chat. Anyone who can read that chat can see the song and station. Click **Open player** for your private controls.

<p align="center">
  <img src="docs/images/player-sample.png" width="484" alt="Sample host player waiting for Pandora, with playback, stations, ratings, DJ access, update and disconnect controls">
</p>

The sample shows the **host’s controls** before a song loads. Use `/access` to let DJs play, pause, skip and switch stations. Only the host can rate songs, manage DJs and disconnect the bot.

## What would you like to see next?

I’d be happy to build versions for Apple devices or Linux if there’s interest. Tell me which device you use. Please suggest features below instead of editing the code yourself.

**[Suggest a feature](https://github.com/Anubiis99/PandoraBot-Downloads/issues/new?template=feature-request.yml)** · [Browse suggestions](https://github.com/Anubiis99/PandoraBot-Downloads/issues)

Suggestions are public and require a GitHub account. Keep tokens, passwords and server details private.
