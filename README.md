<h3 align="center">
  <img src="assets/duly-icon.png" width="64" height="64" align="absmiddle" alt="">
  &nbsp;Duly - Offline macOS Voice Dictation
</h3>

<table>
<tr>
<td width="56%" valign="middle">

**Write emails, messages, and notes with your voice.** Press your shortcut to record. Press it again and Duly pastes your words at the cursor. Or hold it while you speak and release to paste.

- Your audio stays **on your Mac**, and dictation works offline.
- Choose from up to **30 languages**.
- Duly **cleans up your writing**, dropping “um”, “uh”, and repeated words.
- Set a **global shortcut** and keep Duly in your menu bar without a Dock icon.

</td>
<td width="44%" align="center" valign="middle">

<a href="https://github.com/justintylerm/duly/releases/download/v1.11.0/Duly-1.11.0.dmg"><img src="assets/download.png" width="200" alt="Download Duly for Mac"></a>

**Duly 1.11.0** · 14.2 MB installer<br>
Speech model · 335 MB to 1.40 GB<br>
Apple silicon (M1 or later) · macOS 13+

[Release notes and installation help](https://github.com/justintylerm/duly/releases/latest)

</td>
</tr>
</table>

<p align="center">
  <br>
  <img src="assets/duly.gif" width="100%" alt="Duly’s waveform appears at the bottom of the screen as you speak. The dictated sentence appears in a note.">
</p>

## What you can do

| Feature | How it works |
| --- | --- |
| **Dictate and paste** | Press your recording shortcut to start. Press it again to paste the transcript, or press <kbd>Esc</kbd> to discard the recording. The pasted text also stays on your clipboard. A recording stops at 10 minutes and its transcript goes to your clipboard. |
| **Press or hold** | Choose during setup, or change it under **Recording method** in Settings. **Press to start and stop** records until you press the shortcut again. **Hold to talk** records while you hold the shortcut and pastes when you release it. Hold to talk needs a single key or combination. |
| **Clean up writing** | On by default for English. Duly removes filler words such as “um” and “uh”, drops words you repeated and sentences you started over, and fixes the punctuation around them. It also writes out spoken times and email addresses, so “five thirty pm” becomes “5:30 PM”. Turn it off under **Settings → Writing**. |
| **Teach Duly your words** | Open **Settings → Writing**. Under **Dictionary**, enter what Duly heard and what it should write instead, such as a name, a brand, or an uncommon word. Separate several mishearings of one word with commas. Under **Filler words**, add words or phrases to remove, or delete the ones you want to keep. |
| **Speak right away with AirPods** | Bluetooth headsets take a second or two to switch on their microphone. Duly starts recording on your Mac’s mic and moves to the headset once it’s ready, so you can talk the moment you press your shortcut. To change this, click **Bluetooth mic** in Settings and choose **Auto**, **Mac mic**, or **Headphones**. |
| **Keep your clipboard** | Turn on **Keep clipboard** in Settings. In native Mac apps such as Notes, Duly types the transcript at the cursor and leaves what you copied alone. Browsers and other apps that can’t take text directly still get a paste. |
| **Switch languages** | Open **Settings** and click **Dictation language**. If the new language uses a model you already have, you can switch immediately. |
| **Choose a speech model** | Open **Speech model** in Settings to see the models available for your language and their download sizes. Installed models can be used again across app updates. |
| **Set a global shortcut** | Choose your shortcut during setup or change it under **Recording shortcut** in Settings. Use a key combination, a function key, backtick, or a double-tap of a modifier such as Option. The shortcut works while you’re typing in another app. |
| **Move the waveform** | Drag it during recording, or click **Recording position** in Settings to see all nine spots. Duly remembers your choice for each display. |
| **Pause media** | Open your player and choose **Allow** beside **Pause media** during setup or under **Settings → System → Permissions**. Duly pauses authorized players while you record and resumes them when you finish. |
| **Start at login** | Turn on **Start at Login** in Settings to launch Duly when you log in. Close Settings to keep Duly in your menu bar without a Dock icon. |

<p align="left">
  <img src="assets/settings.png" width="680" alt="Duly’s General settings for the recording shortcut, recording method, waveform position, Bluetooth mic, Keep clipboard, dictation language, speech model, and permissions."><br>
  <em>Open Settings from Duly’s menu bar icon to change your shortcut, recording method, waveform position, Bluetooth mic, dictation language, or speech model.</em>
</p>

<p align="left">
  <img src="assets/settings-writing.png" width="680" alt="Duly’s Writing settings with the Clean up writing switch, a Dictionary of words to replace, and a list of filler words to remove."><br>
  <em>Under Writing, turn cleanup on or off, teach Duly names and uncommon words, and choose which filler words it removes.</em>
</p>

## What Duly can access

| Access | What Duly does with it |
| --- | --- |
| **Microphone** | Records your voice only while you dictate. Your Mac turns it into text. Audio is never saved to disk or sent anywhere. |
| **Accessibility** | Watches for your recording shortcut and pastes the transcript at your cursor. Duly doesn’t record or store what you type. |
| **Clipboard** | Writes the transcript so it can paste. Duly never reads what was on your clipboard. |
| **Media players** | If you choose **Allow**, macOS asks for access to each open player. Duly can control Spotify, Music, TV, and saved QuickTime files. Choosing **Skip** lets you start dictating without a media permission prompt. |
| **Internet** | Downloads the speech model once and checks GitHub for updates. Nothing you say or type leaves your Mac. |

Duly has no accounts, analytics, or tracking.

## About the models

Duly reads your Mac’s preferred language and suggests a compatible model on first open. English starts with Cohere Transcribe 2 Nano. The installer includes the app and speech runtimes. Duly downloads the model you choose separately, verifies it, and keeps it on your Mac across updates.

| Model | One-time download |
| --- | ---: |
| Cohere Transcribe 2 Nano | 335 MB |
| Cohere Transcribe 2 | 1.40 GB |
| NVIDIA Parakeet, English | 501 MB |
| NVIDIA Parakeet, Japanese | 489 MB |
| NVIDIA Parakeet, multilingual | 487 MB |

Model availability depends on the language selected in Settings. [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) · [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [NVIDIA Parakeet](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)

<details>
<summary><strong>Install Duly and make your first recording</strong></summary>

1. Open the downloaded disk image, drag **Duly** to **Applications**, eject the disk image, then open Duly from Applications.
2. Click **Download model**. While it downloads, record your shortcut and click the checkmark to confirm it. If your shortcut supports both modes, choose **Tap to talk** or **Hold to talk**.
3. Allow **Microphone** for recording and **Accessibility** for shortcuts and pasting. For **Pause media**, choose **Allow** to approve your open player or **Skip** to set it up later.
4. When you see **You’re all set**, click **Start dictating**. Click in a text field, press your shortcut to record, then press it again to paste. If you chose **Hold to talk**, hold the shortcut while you speak and release it.

Duly is signed with a Developer ID certificate and notarized by Apple.

</details>

<details>
<summary><strong>Update an existing installation</strong></summary>

Right-click the three bars in the menu bar and choose **Check for Updates…** to get 1.11.0.

With **Automatically Check for Updates** selected in the menu bar, Duly checks when you launch the app, when you reopen Settings, and periodically while it runs. If an update is available, choose **Install Update**. Deselect it to stop those checks. **Check for Updates…** still works. Your shortcut and downloaded speech models carry over. After updating to 1.9.2 from an earlier version, macOS asks for Microphone and Accessibility one more time. Later updates keep them.

If you’re on **1.5.0**, install **1.5.1** first and let it reopen to save your English model. Then check again for the latest version. If you installed from an older ZIP, quit Duly and install the DMG once to get the in-app updater. macOS may ask you to approve permissions again.

</details>

[Report a security issue privately](https://github.com/justintylerm/duly/security/advisories/new)
