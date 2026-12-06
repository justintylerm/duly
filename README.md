<h3 align="center">
  <img src="assets/duly-icon.png" width="64" height="64" align="absmiddle" alt="">
  &nbsp;Duly - Offline macOS Voice Dictation
</h3>

<table>
<tr>
<td width="56%" valign="middle">

**Write emails, messages, and notes with your voice.** Press your shortcut to record. Press it again and Duly pastes your words at the cursor. Or hold it while you speak and release to paste.

- Your audio stays **on your Mac**, and dictation works offline.
- Choose from up to **26 different languages**.
- Set a **global shortcut** and keep Duly in your menu bar without a Dock icon.

</td>
<td width="44%" align="center" valign="middle">

<a href="https://github.com/justintylerm/duly/releases/download/v1.9.1/Duly-1.9.1.dmg"><img src="assets/download.png" width="200" alt="Download Duly for Mac"></a>

**Duly 1.9.1** · 11.5 MB installer<br>
NVIDIA Parakeet · ~487–501 MB<br>
Apple silicon (M1 or later) · macOS 13+

[Release notes and installation help](https://github.com/justintylerm/duly/releases/latest)

</td>
</tr>
</table>

<p align="center">
  <br>
  <img src="assets/duly.gif" width="100%" alt="Duly’s waveform appears at the bottom of the screen as you speak. The dictated sentence appears in a note.">
</p>

## First time opening Duly

Duly isn’t notarized by Apple, so the first time you open it your Mac shows a safety notice.

1. Open **System Settings → Privacy & Security** and scroll down to **Security**.
2. Click **Open Anyway** beside Duly and confirm.

You only do this once. Updates install without it.

## What you can do

| Feature | How it works |
| --- | --- |
| **Dictate and paste** | Press your recording shortcut to start. Press it again to paste the transcript, or press <kbd>Esc</kbd> to discard the recording. The pasted text also stays on your clipboard. A recording stops at 10 minutes and its transcript goes to your clipboard. |
| **Press or hold** | Choose during setup, or change it under **Recording method** in Settings. **Press to start and stop** records until you press the shortcut again. **Hold to talk** records while you hold the shortcut and pastes when you release it. Hold to talk needs a single key or combination. |
| **Switch languages** | Open **Settings → Dictation language → Change**. If the new language uses a model you already have, you can switch immediately. |
| **Set a global shortcut** | Choose your shortcut during setup or change it under **Recording shortcut** in Settings. You can use a key, a key combination, or a double-tap of a modifier such as Option. The shortcut works while you’re typing in another app. Duly tells you when the key you picked will stop typing in other apps. |
| **Move the waveform** | Drag it during recording, or click **Waveform position** in Settings to see all nine spots. Duly remembers your choice for each display. |
| **Pause media** | Duly can pause Apple Music, Spotify, Apple TV, and saved QuickTime files while you speak, then resume playback when you finish. |
| **Start at login** | Turn on **Start at Login** in Settings to launch Duly when you log in. Close Settings to keep Duly in your menu bar without a Dock icon. |

<p align="left">
  <img src="assets/settings.png" width="376" alt="Duly Settings with the backtick recording shortcut, the recording method set to Press, the waveform set to Bottom Center, and permissions allowed."><br>
  <em>Open Settings from Duly’s menu bar icon to change your shortcut, recording method, waveform position, or dictation language.</em>
</p>

## What Duly can access

| Access | What Duly does with it |
| --- | --- |
| **Microphone** | Records your voice only while you dictate. Your Mac turns it into text. Audio is never saved to disk or sent anywhere. |
| **Accessibility** | Watches for your recording shortcut and pastes the transcript at your cursor. Duly doesn’t record or store what you type. |
| **Clipboard** | Writes the transcript so it can paste. Duly never reads what was on your clipboard. |
| **Media players** | Pauses and resumes Apple Music, Spotify, Apple TV, and QuickTime Player. macOS asks before Duly controls each one. |
| **Internet** | Downloads the speech model once and checks GitHub for updates. Nothing you say or type leaves your Mac. |

Duly has no accounts, analytics, or tracking.

## About the models

Duly uses NVIDIA’s Parakeet speech models. Choose your language on first open. Duly shows the download size, verifies the model, and keeps it on your Mac for future app updates. Once it’s ready, you can dictate offline. [Learn more about Parakeet ↗](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)

| Language choice | One-time download |
| --- | ---: |
| English | 501 MB |
| Japanese | 489 MB |
| Multiple languages · 25 European languages, including English | 487 MB |

<details>
<summary><strong>Install Duly and make your first recording</strong></summary>

1. Open the downloaded disk image, drag **Duly** to **Applications**, eject the disk image, then open Duly from Applications.
2. Choose your dictation language and click **Download model**. While it downloads, record your shortcut and click the checkmark to save it. Then choose **Press to start and stop** or **Hold to talk**.
3. Allow **Microphone** to record and **Accessibility** to use the global shortcut and paste text.
4. When you see **You’re all set**, click **Start dictating**. Click in a text field, press your shortcut to record, then press it again to paste. If you chose **Hold to talk**, hold the shortcut while you speak and release it.

macOS asks you to confirm the first time you open Duly. Follow [First time opening Duly](#first-time-opening-duly) above.

</details>

<details>
<summary><strong>Update an existing installation</strong></summary>

Right-click the three bars in the menu bar and choose **Check for Updates…** to get 1.9.1.

With **Automatically Check for Updates** selected in the menu bar, Duly checks when you launch the app, when you reopen Settings, and periodically while it runs. If an update is available, choose **Install Update**. Deselect it to stop those checks. **Check for Updates…** still works. Your shortcut and downloaded speech models carry over. After updating to 1.9.1, macOS asks for Microphone and Accessibility one more time. Later updates keep them.

If you’re on **1.5.0**, install **1.5.1** first and let it reopen to save your English model. Then check again for the latest version. If you installed from an older ZIP, quit Duly and install the DMG once to get the in-app updater. macOS may ask you to approve permissions again.

</details>

[Report a security issue privately](https://github.com/justintylerm/duly/security/advisories/new)
