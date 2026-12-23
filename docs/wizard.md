# Host PandoraBot 1.6.2 with the Windows setup wizard

[Project page](../README.md) · [Listener and DJ guide](listeners.md) · [Next session](#next-session) · [Updates](#update-pandorabot)

You’ll run the bot and Pandora on one Windows PC. The **Discord application owner** hosts the session. Use a private server you manage, a regular voice channel with a spare spot, and a chat where you want the song card to appear.

## 1. Get the files

[Download the Windows wizard preview ZIP](https://github.com/Anubiis99/PandoraBot-Downloads/releases/download/wizard-preview-7/PandoraBot-Wizard-Preview-7-Windows-x64.zip). Right-click the ZIP and choose **Extract All**. Pick an empty folder where you can leave PandoraBot. Extracting over an older copy can leave extra files behind. Node.js and the bot libraries are included. Use Edge or Chrome.

Open **PandoraBot.exe** for setup and every session after that. Keep the **app** and **extension** folders beside it. The wizard’s **Setup guide** button brings you back to this page.

![First screen of the PandoraBot setup wizard](images/wizard.png)

## 2. Connect Discord

1. Sign in to the [Discord Developer Portal](https://discord.com/developers/applications) as the person who will host. Choose **New Application** and name it **Pandora Bot**, or open the dedicated bot you already own.
2. Open the **Installation** tab in the left sidebar.
3. Scroll to **Install Link**, open the dropdown, select **None** and click **Save Changes**.
4. Open **Bot**, turn off **Public Bot** and click **Save Changes** again. Leave privileged intents off and the Interactions Endpoint URL empty.

![Step 2 in the wizard showing Installation, Install Link, None and Save Changes](images/wizard-installation.png)

5. In the wizard, choose **I’ve saved the settings**. Reuse the saved bot token if you have one. Otherwise, obtain it on the **Bot** page. **Reset Token** invalidates the previous token, so use it only if needed. Paste the bot token into the wizard’s hidden prompt. Saving it for your Windows account is optional.
6. Click **Invite my bot**. Select your server in Discord. Click **Authorize**.
7. Wait for the browser or Pandora step and keep the wizard running. You only need the invite once.

![Invite my bot opens Discord](images/wizard-invite.png)

Keep tokens and verification codes out of screenshots, Discord chat and GitHub. The wizard needs the **bot token**. You’ll enter your Pandora credentials only on Pandora’s own site.

[Discord app installation](https://docs.discord.com/developers/resources/application) · [Discord bot setup](https://docs.discord.com/developers/quick-start/getting-started)

## 3. Load the browser extension

In the wizard, choose **Edge** or **Chrome**. If setup skipped this screen, click **Extension setup** below **Open Pandora**. Select **Open extensions + copy folder path** for your browser. Use a regular browser window for setup.

| Edge | Chrome |
| --- | --- |
| ![Edge extension setup](images/wizard-browser.png) | ![Chrome extension setup](images/wizard-chrome.png) |

| Browser | Open in a regular window | Under PandoraBot → Details |
| --- | --- | --- |
| [Edge](https://learn.microsoft.com/en-us/microsoft-edge/extensions/getting-started/extension-sideloading) | `edge://extensions` | Allow in InPrivate |
| [Chrome](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world) | `chrome://extensions` | Allow in Incognito |

1. Turn on **Developer mode** and click **Load unpacked**.
2. In the folder box, press **Ctrl + V** and click **Select Folder**. Choose the **extension** folder beside **PandoraBot.exe**. Leave the files inside it alone.
3. On **PandoraBot • Voice bridge**, click **Details** and enable the private-window setting above. Click **Continue to Pandora** in the wizard.

**Already installed?** Choose **Already installed? Check settings or update** in the wizard. Check that PandoraBot is enabled and has private-window access. If you changed files in the same folder, click **Reload**. If the folder moved, use **Load unpacked** with the new path. A normal restart only needs the [two connection checks](#next-session).

![The live Edge extensions menu showing PandoraBot Voice bridge](images/edge-menu.png)

## 4. Start the music

1. Click **Open Pandora** in the wizard. In the private window, verify you’re on [www.pandora.com](https://www.pandora.com/), sign in and play a station.
2. Open **My Collection → Stations** and scroll to load the stations you want available in Discord.
3. With that private Pandora tab selected, click **Extensions** (the puzzle piece) → **PandoraBot • Voice bridge**. Click **Connect** if shown. **ON** means the tab is connected. Keep the wizard and Pandora tab open. If a separate audio tab says to keep it open, leave it open too.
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

## Desktop shortcut

On **You’re on the air**, leave **Create desktop shortcut** checked and click **Minimize to keep playing**. Keep the extracted folder in place. If you uncheck the box, the wizard remembers your choice. You can check it again on a later visit.

![Final wizard screen with Create desktop shortcut checked above Minimize to keep playing](images/wizard-live.png)

## Next session

Double-click **PandoraBot** on the desktop or open **PandoraBot.exe**. If you saved your token, click **Start PandoraBot**. The wizard checks your Discord server automatically. **After every restart, check both connections.**

![Returning host screen with the two connection checks](images/wizard-restart.png)

1. **Browser → ON.** On the playing private Pandora tab, click **PandoraBot • Voice bridge** in the extensions menu. Click **Connect** if offered or **Retry** after an error. Wait for **ON**. If the tab already reconnected, go straight to Discord.
2. **Discord → LIVE.** Join a voice channel. In server chat, click **Open player** on the existing card. If there’s no card, select `/pandora` from Discord’s command list and press Enter. Look for **LIVE** on the extension and **You’re on the air** in the wizard.

If you see **ON** without **LIVE**, the tab is connected and Discord voice still needs to start. If the extension is missing, check [Edge or Chrome settings](#3-load-the-browser-extension).

## Update PandoraBot

In Preview 7, **Check for updates** in the extension and **Update** in Discord point to the [GitHub download page](https://github.com/Anubiis99/PandoraBot-Downloads). Updates are manual.

1. Compare the preview number in the ZIP filename with the one on GitHub. The extension version may stay the same across wizard previews.
2. End the session, close the private player and stop the wizard. Back up the current folder.
3. Extract the new ZIP to a clean folder. If using the same path, reload the extension. If you changed the path, load the new extension folder and check its private browsing permission.
4. Open **PandoraBot.exe** in the new folder and reconnect. If you had a shortcut, leave **Update desktop shortcut** checked and click **Minimize to keep playing**. To go back, restore the previous folder and its matching extension.

## Troubleshooting

Choose **Troubleshoot invites** on the invitation screen for help with Discord permissions.

| Symptom | Check first |
| --- | --- |
| Discord won’t let me add the bot | In the Discord Developer Portal, open your app’s **Installation** tab. If **Guild Install** is off, turn it on and click **Save Changes**. Reopen the invite. |
| `/pandora` sends as text | Wait for the wizard to reach voice setup, verify the bot is a member and check **Use Application Commands**. Pick the suggestion in server chat. |
| The server check is taking a while | Wait for Discord to respond. Clicking the extension cannot finish the server check. If it times out, check your internet connection and restart PandoraBot. |
| The extension shows **!** | Keep one wizard running, then click **Retry**. Check private browsing permission and that you selected the playing tab. |
| Voice is silent | Check **LIVE**, the meter, Pandora’s volume and the bot’s **Speak** permission. Ask listeners to check local mute. |
| Only recent stations appear | Open **My Collection → Stations**, scroll, then run `/list` again. Numbers may change after reconnecting. |
| The player says **LAST PLAYED** | Join voice as the app owner and press **Open player** to start another session. |

![Wizard invite troubleshooting](images/wizard-troubleshooting.png)

## On the host PC

The extension sends the selected tab’s audio to the local bot during voice. It also reads playback details and loaded stations. PandoraBot doesn’t ask for a microphone or store your Pandora password. Private windows in the same browser profile can share a login.

The Windows folder `%LOCALAPPDATA%\PandoraBot` can contain your shortcut preference in `desktop-shortcut.off`, your browser choice in `wizard-browser.txt`, a Windows-encrypted key in `wizard.dat`, an older encrypted token in `bot.xml`, DJ IDs in `access` and message IDs in `panels`. Keep this folder private. Share only the [listener guide](listeners.md) with your group.
