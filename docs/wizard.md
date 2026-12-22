# Host PandoraBot 1.6.2 with the Windows setup wizard

[Project page](../README.md) · [Listener and DJ guide](listeners.md) · [Next session](#next-session) · [Updates](#update-pandorabot)

You’ll run the bot and Pandora on one Windows PC. The **Discord application owner** hosts the session. Use a private server you manage, a regular voice channel with a spare spot, and a chat where you want the song card to appear.

## 1. Get the files

[Download the Windows wizard preview ZIP](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/wizard-preview-4/PandoraBot-Wizard-Preview-4-Windows-x64.zip) under **Releases**. Select **Extract All** and keep the folder in a permanent location. The ZIP includes Node.js and the bot libraries. Use a current version of Edge or Chrome.

Open **PandoraBot.exe** to begin. Run **Start.cmd** only if you prefer a console. Never start both. Use **Setup.html** in the extracted folder for the illustrated checklist. To check the bundle, open a terminal there and run `.\Start.cmd test`. This checks local libraries without signing in.

![First screen of the PandoraBot setup wizard](images/wizard.png)

## 2. Connect Discord

1. Sign in to the [Discord Developer Portal](https://discord.com/developers/applications) as the person who will host. Choose **New Application** and name it **Pandora Bot**, or open the dedicated bot you already own.
2. Open the **Installation** tab in the left sidebar.
3. Scroll to **Install Link**, open the dropdown, select **None** and click **Save Changes**.
4. Open **Bot**, turn off **Public Bot** and click **Save Changes** again. Leave privileged intents off and the Interactions Endpoint URL empty.

![Step 2 in the wizard showing Installation, Install Link, None and Save Changes](images/wizard-installation.png)

5. In the wizard, choose **I’ve saved the settings**. Reuse the saved bot token if you have one. Otherwise, obtain it on the **Bot** page. **Reset Token** invalidates the previous token, so use it only if needed. Paste the bot token into the launcher’s hidden prompt. Saving it for your Windows account is optional.
6. Click **Invite my bot**. Select your server in Discord. Click **Authorize**.
7. Wait for the browser or Pandora step and keep the launcher running. You only need the invite once.

![Invite my bot opens Discord](images/wizard-invite.png)

Keep tokens and verification codes out of screenshots, Discord chat and GitHub. The launcher needs the **bot token**. You’ll enter your Pandora credentials only on Pandora’s own site.

[Discord app installation](https://docs.discord.com/developers/resources/application) · [Discord bot setup](https://docs.discord.com/developers/quick-start/getting-started)

## 3. Load the browser extension

Choose **Edge** or **Chrome** in the wizard. Click the button that opens extensions and copies the folder path. In **Load unpacked**, paste that path into the folder box with **Ctrl + V**. If the page doesn’t open, use the address below.

![Browser selection and extension instructions](images/wizard-browser.png)

| Browser | Open in a regular window | Under PandoraBot → Details |
| --- | --- | --- |
| [Edge](https://learn.microsoft.com/en-us/microsoft-edge/extensions/getting-started/extension-sideloading) | `edge://extensions` | Allow in InPrivate |
| [Chrome](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world) | `chrome://extensions` | Allow in Incognito |

Turn on **Developer mode**, select **Load unpacked** and choose the **extension** subfolder containing `manifest.json`. Enable the private-window setting above. Find **PandoraBot • Voice bridge** under the puzzle-piece icon.

![The live Edge extensions menu showing PandoraBot Voice bridge](images/edge-menu.png)

## 4. Start the music

1. Click PandoraBot in your regular browser window. In the private window, verify you’re on [www.pandora.com](https://www.pandora.com/), sign in and play a station.
2. Open **My Collection → Stations** and scroll to load the stations you want available in Discord.
3. With that private Pandora tab selected, click PandoraBot again. **ON** means the tab is connected. Keep the launcher and Pandora tab open. If a separate audio tab says to keep it open, leave it open too.
4. Join a voice channel. In your chosen server chat, type `/pan` and select **/pandora** from Discord’s suggestions. Wait for **LIVE**. Open the extension to check the meter, then click outside to dismiss it.

| Pandora playback | Connected extension |
| --- | --- |
| ![A playing track in Pandora](images/now-playing.png) | ![Live tab audio meter in the 1.6.2 popup](images/popup.png) |

**What others see** — The bot updates the same message in the chat you used. Anyone with read access can see the song, station, voice channel and available artwork, even outside voice. The last song remains after disconnect. Choose a restricted chat if you want a limited audience.

## 5. Manage the session

![Private host controls with playback, ratings, DJs, Update and Disconnect](images/host-player.png)

- **Open player** opens a private view. Reopen it after about 14 minutes. Use **Stations** for a private picker or see the [command table](listeners.md#dj-controls).
- **DJs** or `/access` opens your checklist. Check a name to grant playback and station controls. Uncheck it to revoke. **Find member** searches for missing names. Changes save immediately for this application, host and server on your PC.
- **Like** and **Dislike** rate the track on your Pandora account. Dislike may advance playback. Only the host gets these controls.
- **Disconnect in Discord** ends voice. Leaving the voice channel also ends your session. **Disconnect in the extension** stops the tab capture as well. Pandora may keep playing locally. Sign out on Pandora or close all private windows for that profile when finished.

## Next session

Run **PandoraBot.exe**, choose **Start PandoraBot** if you saved your token, open PandoraBot, start a station and click the extension on that tab. Once **ON** appears, join voice and press **Open player** on the existing card or run `/pandora`.

## Update PandoraBot

**Check for updates** in the extension opens [GitHub Releases](https://github.com/Anubiis99/PandoraBot-Downloads/releases/latest). **Update** in Discord gives the host the same link. This link shows stable releases. For wizard previews, see [all releases](https://github.com/Anubiis99/PandoraBot-Downloads/releases). Updates are manual.

1. Compare the release version with the one in your popup. Download the new Windows x64 ZIP.
2. End the session, close the private player and stop the launcher. Back up the current folder.
3. Extract the new ZIP to a clean folder. If using the same path, reload the extension. If you changed the path, load the new extension folder and check its private browsing permission.
4. Restart with the launcher included in the new ZIP and reconnect. To go back, restore the previous folder and its matching extension.

## Troubleshooting

Choose **Troubleshoot invites** on the invitation screen for help with Discord permissions.

| Symptom | Check first |
| --- | --- |
| Discord won’t let me add the bot | In the Discord Developer Portal, open your app’s **Installation** tab. If **Guild Install** is off, turn it on and click **Save Changes**. Reopen the invite. |
| `/pandora` sends as text | Wait for the wizard to reach voice setup, verify the bot is a member and check **Use Application Commands**. Pick the suggestion in server chat. |
| The extension shows **!** | Keep one launcher running, then click **Retry**. Check private browsing permission and that you selected the playing tab. |
| Voice is silent | Check **LIVE**, the meter, Pandora’s volume and the bot’s **Speak** permission. Ask listeners to check local mute. |
| Only recent stations appear | Open **My Collection → Stations**, scroll, then run `/list` again. Numbers may change after reconnecting. |
| The player says **LAST PLAYED** | Join voice as the app owner and press **Open player** to start another session. |

![Wizard invite troubleshooting](images/wizard-troubleshooting.png)

## On the host PC

The extension sends the selected tab’s audio to the local bot during voice. It also reads playback details and loaded stations. PandoraBot doesn’t ask for a microphone or store your Pandora password. Private windows in the same browser profile can share a login.

The Windows folder `%LOCALAPPDATA%\PandoraBot` can contain your browser choice in `wizard-browser.txt`, a Windows-encrypted key in `wizard.dat`, an encrypted console token in `bot.xml`, DJ IDs in `access` and message IDs in `panels`. Keep this folder private. Share only the [listener guide](listeners.md) with your group.
